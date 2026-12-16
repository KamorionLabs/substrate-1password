# substrate-1password

Agents running on [Agent Substrate](https://github.com/agent-substrate/substrate)
use credentials kept in 1Password without ever holding them: a catalog lets
them discover what exists, a controller binds each credential to its host in
the actors' egress policies, and a credential provider plugin resolves it
when the egress gateway injects it.

Design: [DESIGN.md](DESIGN.md).

- Credential provider: public, in
  [KamorionLabs/credprovider-1password](https://github.com/KamorionLabs/credprovider-1password).
- Catalog, policy controller, delegated tokens: design only.
