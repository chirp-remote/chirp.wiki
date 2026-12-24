Chirp is an on-demand remote support tool. It is open source under AGPL-3.0-only, and owned by Fabrintek Engenharia Digital Ltda. Both people run the same binary. One reads out their code, or sends their link, and the other types it into their own Chirp. The first person allows the connection in Chirp's own prompt, and the second person can then see and control their screen. There is no installation, no standing agent and no account.

This wiki is a map and a set of explainers. **The repository is the source of truth.** When a page here disagrees with the code or with `docs/`, the repository wins, and the page needs fixing.

## Start here

| If you want to… | Read |
| --- | --- |
| See Chirp as people will meet it | [usechirp.app](https://usechirp.app) |
| Know where it stands today | [README, Status](https://github.com/chirp-remote/chirp#status), and the [releases](https://github.com/chirp-remote/chirp/releases) |
| Understand what Chirp is and why it works this way | [docs/product-model.md](https://github.com/chirp-remote/chirp/blob/main/docs/product-model.md) |
| Know how relays work, why they don't form a cluster, and the blind Nostr path | [[How relays work]] |
| Run a relay (Proxmox LXC, Podman, systemd) | [docs/relay.md](https://github.com/chirp-remote/chirp/blob/main/docs/relay.md) |
| Know what Chirp's default network asks of a relay (it is not taking on servers yet) | [docs/joining-the-network.md](https://github.com/chirp-remote/chirp/blob/main/docs/joining-the-network.md) |
| See whether the default network is up | [status.usechirp.app](https://status.usechirp.app) |
| Make sessions work across NATs (STUN/TURN) | [docs/stun-turn.md](https://github.com/chirp-remote/chirp/blob/main/docs/stun-turn.md) |
| Try Chirp from source | [README](https://github.com/chirp-remote/chirp#try-it-from-source) |
| Contribute | [CONTRIBUTING.md](https://github.com/chirp-remote/chirp/blob/main/CONTRIBUTING.md), [docs/branching.md](https://github.com/chirp-remote/chirp/blob/main/docs/branching.md), [docs/protocol.md](https://github.com/chirp-remote/chirp/blob/main/docs/protocol.md) |
| See the pipeline and its security gates | [docs/devsecops.md](https://github.com/chirp-remote/chirp/blob/main/docs/devsecops.md) |
| See where Chirp sits beside remotekit and Barahn | [ECOSYSTEM.md](https://github.com/chirp-remote/chirp/blob/main/ECOSYSTEM.md) |
| Ask a question, or discuss an idea | [Discussions](https://github.com/chirp-remote/chirp/discussions). Never post a Chirp code or link there |
| Report a vulnerability | [SECURITY.md](https://github.com/chirp-remote/chirp/blob/main/SECURITY.md). Do not open a public issue |

Everyone taking part follows the [Code of Conduct](https://github.com/chirp-remote/chirp/blob/main/CODE_OF_CONDUCT.md).

Planned work is tracked in the [issues](https://github.com/chirp-remote/chirp/issues) and on the [Chirp roadmap](https://github.com/orgs/chirp-remote/projects/1).
