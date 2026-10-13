Chirp is an on-demand remote support tool. It is open source under AGPL-3.0-only, and owned by Fabrintek Engenharia Digital Ltda. Both people run the same binary. One reads out their code, or sends their link, and the other types it into their own Chirp. The first person allows the connection in Chirp's own prompt, and the second person can then see and control their screen. There is no installation, no standing agent and no account.

This wiki is a map and a set of explainers. **The repository is the source of truth.** When a page here disagrees with the code or with `docs/`, the repository wins, and the page needs fixing.

## Start here

| If you want to… | Read |
| --- | --- |
| Understand what Chirp is and why it works this way | [docs/product-model.md](https://github.com/barahn/chirp/blob/develop/docs/product-model.md) |
| Know how relays work, why they don't form a cluster, and the blind Nostr path | [[How relays work]] |
| Run a relay (Proxmox LXC, Podman, systemd) | [docs/relay.md](https://github.com/barahn/chirp/blob/develop/docs/relay.md) |
| Make sessions work across NATs (STUN/TURN) | [docs/stun-turn.md](https://github.com/barahn/chirp/blob/develop/docs/stun-turn.md) |
| Try Chirp from source | [README](https://github.com/barahn/chirp#try-it-from-source) |
| Continue development | [HANDOFF.md](https://github.com/barahn/chirp/blob/develop/HANDOFF.md), [CONTRIBUTING.md](https://github.com/barahn/chirp/blob/develop/CONTRIBUTING.md), [docs/branching.md](https://github.com/barahn/chirp/blob/develop/docs/branching.md) |
| See the pipeline and its security gates | [docs/devsecops.md](https://github.com/barahn/chirp/blob/develop/docs/devsecops.md) |
| See where Chirp sits beside remotekit and Barahn | [ECOSYSTEM.md](https://github.com/barahn/chirp/blob/develop/ECOSYSTEM.md) |
| Report a vulnerability | [SECURITY.md](https://github.com/barahn/chirp/blob/develop/SECURITY.md). Do not open a public issue |

Planned work is tracked in the [issues](https://github.com/barahn/chirp/issues) and on the [Chirp roadmap](https://github.com/orgs/barahn/projects/2).
