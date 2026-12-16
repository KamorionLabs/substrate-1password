# substrate-1password: design

Status: draft. The credential provider is built and runs in production
(Agent Substrate v1.0.1 on Scaleway Kapsule, see
[KamorionLabs/substrate-scaleway](https://github.com/KamorionLabs/substrate-scaleway));
the catalog and the policy controller are design only.

## Goal

Agents running as Agent Substrate actors use secrets kept in 1Password
**without ever holding them**, and **without anyone declaring each secret**
(no ExternalSecret, no Kubernetes Secret per credential). An actor can
discover what credentials exist for it, then simply call the API: the egress
gateway puts the secret in the request.

Two Substrate properties drive the design:

- An actor's memory is snapshotted to object storage on suspend. A secret an
  actor reads ends up in its snapshots: actors must not read secrets.
- Substrate's egress gateway can replace a request header with a credential
  resolved by a **credential provider** plugin, so the actor never sees it
  (`docs/guides/egress-credential-injection.md`). The credential is chosen by
  the actor's `EgressPolicy` rule for the destination host, not by the actor:
  the value the actor puts in the header is discarded.

## Components

One Go binary, three roles, one 1Password service account.

```
              list_credentials (metadata only)
  actor ───────────────────────────────────────► catalog ──┐
    │   (actor JWT injected by the gateway)                │
    │                                                      │  1Password SDK
    │ HTTPS api.example.com, Authorization: placeholder    │  (service account,
    ▼                                                      │   read-only, agent
  egress gateway ── FetchSecret(uri, actor SPIFFE) ──► provider ─┤   vaults only)
    │                                                      │
    ▼                                                      │
  api.example.com  (Authorization: Bearer <secret>)        │
                                                           │
  ate-api-server ◄── Create/UpdateActorEgressPolicy ── policy controller
```

### 1. Catalog (discovery)

An HTTP service, offered to agents as a tool (`list_credentials`, plain HTTP
or MCP). It returns, for the vaults the caller's atespace may use:

- item title, category, tags, websites, field titles;
- for each item: `injected for <host> as <header>`, or `not injectable`
  (database passwords, SSH keys, certificates: these go through CI).

Never a value. It identifies the caller with an **actor JWT** that the egress
gateway injects (`replaceHeaders` + `actorJwt`, audience of the catalog), and
verifies against Substrate's actor JWT issuer: an actor cannot pose as
another atespace.

The overview listing of the SDK (`Items.List`) carries title, category,
websites and tags without values; field titles need `Items.Get`, which
returns values to the catalog process: it drops them at once and caches
metadata only.

### 2. Policy controller

Watches the agent vaults and writes the `EgressPolicy` of every actor in the
mapped atespaces: for each injectable item, an `https` rule on its host with
`replaceHeaders` naming the item's credential URI. Adding an item to a vault
makes it usable within a reconcile period; removing it removes the rule.

- The `EgressPolicy` is a singleton per actor, created before the actor
  resumes. The controller owns only the rules whose `credentialUri` names
  this provider, and leaves every other rule as it is (merge, with the
  policy's `uid`/`version` for optimistic concurrency).
- New actors: reconcile on actor creation (watch or short poll), and an
  admission-time path for actors created suspended.
- Principal: its own ServiceAccount, with an atespace-scoped role able to
  update egress policies; never owner.

### 3. Credential provider

Published separately, Apache-2.0:
[KamorionLabs/credprovider-1password](https://github.com/KamorionLabs/credprovider-1password),
image `ghcr.io/kamorionlabs/credprovider-1password` (signed with cosign).

Implements `CredentialProvider.FetchSecret` (`api/credprovider/v1`), on the
model of `cmd/credential-provider/kubernetes-secrets` and
`agent-substrate-plugins/credprovider-gcp-secret-manager`:

- serves mTLS; admits only the egress gateway's identity
  (`spiffe://cluster.local/ns/ate-system/sa/atenet-egress`);
- reads the actor's atespace from `actor_spiffe_id` and enforces the
  **atespace -> vaults** map, default deny; `PermissionDenied` otherwise;
- resolves `ate-secret://1password.com/vaults/<vault-id>/items/<item-id>/fields/<field-id>`
  by IDs (1 request instead of 3 by title), caches values in memory for a
  short TTL (default 5 min) to stay within the account's request quota;
- logs each resolution: actor, URI, outcome; never the value.

## Conventions in the vault

An item is injectable when the controller can tell **where** and **how**:

| What | Source, first match wins |
|---|---|
| Destination host | tag `agent:host=<host>`; else the item's websites (Login, Password); else a field titled `hostname` (API Credential) |
| Header | tag `agent:header=<name>`; default `Authorization` |
| Prefix | tag `agent:prefix=<text>`; default `Bearer ` when the header is `Authorization`, none otherwise |
| Field | tag `agent:field=<title>`; default `credential`, else `password` |

One credential per (atespace, host, header): Substrate rules match host and
port, not path. A conflict (two items for the same host and header) injects
neither, and the catalog reports it.

## Mapping atespaces to vaults

A ConfigMap, the single place where access is granted:

```yaml
atespaces:
  team-internal: [Agents]                 # a shared agent vault
  customer-a: ["Agents - Customer A"]     # one vault per customer
```

The 1Password service account reads exactly the union of these vaults, read
only. Use a service account of its own, not one shared with other tools
(independent revocation); its token is the only static secret: a Kubernetes Secret in the
provider's namespace.

## Trust boundaries

| If compromised | Exposure |
|---|---|
| An actor | Nothing stored: it can only call the hosts its policy allows, with the credential bound to each host. It cannot send a secret elsewhere. |
| The catalog | Metadata of the agent vaults. |
| The provider pod | Every secret in the agent vaults (service account token). Hence: dedicated vaults, read only, mTLS with pinned caller, no other ingress. |
| The policy controller | Can rewrite egress policies of the mapped atespaces (e.g. open hosts). It never reads secret values. |

## Delegated tokens

An item can hold an OAuth refresh token instead of a static secret, for an
agent that acts as a person (for example Microsoft Graph with delegated
permissions, consented by that person). The provider exchanges it for a
short-lived access token, caches it until shortly before expiry, and the
gateway injects the access token; the agent holds neither.

- The atespace -> vaults map binds each person's item to that person's
  atespace only.
- Identity providers that rotate refresh tokens on use (Entra ID does) need
  the newest token stored somewhere the provider can write: 1Password stays
  read only, so the provider keeps it in a secret store of its own (one entry
  per person), the 1Password item holding only the initial token.
- Content the agent reads with such a token (mail, chat) is untrusted input:
  give it read and draft scopes, not send.

## Out of scope

- Non-HTTP secrets (database passwords, SSH keys): CI runs the actions that
  need them; agents open pull requests and trigger workflows.
- Cloud credentials: short-lived tokens through OIDC federation of actor
  JWTs, and the existing `credprovider-token-exchange` where an RFC 8693
  endpoint exists.
- Writing to 1Password.

## Open questions

1. 1Password request quota of a business account for a service account,
   and the cost of `Items.Get` for field titles (catalog).
2. Item tags as the convention carrier: acceptable in a vault that other
   tools also use?

3. Does a running actor pick up an updated `EgressPolicy` at once, or on its
   next resume? (gateway caching of `GetActorEgressPolicy`)

Answered: an `http` rule can target an in-cluster Service with `actorJwt`
injection, which the catalog's identity relies on.

## Plan

1. Provider (`FetchSecret`, atespace -> vault map, cache): done,
   [credprovider-1password](https://github.com/KamorionLabs/credprovider-1password).
2. Catalog, with actor JWT verification.
3. Policy controller.
4. Delegated token mode of the provider.
