Chirp's relays are standalone. Two of them never share state, so they don't group into a cluster or a federation. A Chirp is never a node that relays for other people either. This page explains why, and what replaces the idea of a relay network.

The authoritative text is decision 5 in [docs/product-model.md](https://github.com/barahn/chirp/blob/develop/docs/product-model.md). Running a relay is covered in [docs/relay.md](https://github.com/barahn/chirp/blob/develop/docs/relay.md).

## What a relay does today

`cmd/chirp-relay` introduces two Chirps and carries what they need to set up a connection:

- It gives each running Chirp a **code** and a **share link**.
- It matches a typed code, or an opened link, with the Chirp that owns it, and **throttles guesses** per client address.
- It carries the **consent request** to the owner, and the answer back.
- It relays the **WebRTC signalling** (offers, answers, ICE candidates) between the two ends.

The session itself (screen, input, clipboard, files) does **not** pass through the relay. It travels over WebRTC between the two Chirps: directly when the network allows it, through a TURN server when it does not ([docs/stun-turn.md](https://github.com/barahn/chirp/blob/develop/docs/stun-turn.md)).

## Why relays are islands

- **All state is in memory, in one process.** Codes, links and sessions live inside that process. A second relay knows nothing about them.
- **Both ends must use the same relay.** A code issued by relay A doesn't exist on relay B. Chirp is pointed at one relay with `-relay` or `CHIRP_RELAY`.
- **No replicas behind a load balancer.** Two instances would not share state, so a code redeemed on the other instance would not be found. One small instance serves many users, because signalling is a few kilobytes per session.
- **A restart forgets everything.** Each running Chirp registers again on its own and shows a new code. Links shared before the restart stop working.

Today's relay is *trusted*: it sees the codes it routes by, so it could impersonate either end. That's acceptable for a relay its users run or trust themselves. It's the reason no public relay is offered on this model.

## Why not a cluster, or a network of Chirps

The first idea was that every running Chirp would also be a node, relaying for others. Decision 5 dropped it on purpose. [remotekit](https://github.com/barahn/remotekit) already carries signalling over **public Nostr relays**, encrypted end to end. That makes an existing, decentralized network a carrier that sees nothing, so Chirp does not have to invent and run a node network of its own.

There is also a practical reason the binary can't be that node: a Chirp runs only while someone needs help, on ordinary desktops behind NATs. It is the opposite of an always-on, reachable server.

## What comes next: the blind design (decision 5)

This has to be in place before Chirp offers a public relay to anyone.

- **Codes grow to 6 + 4 digits**, read as `482-913-5071`.
  - The first six are the **routing** part: the network sees them, and they lead to the owner.
  - The last four are a **secret** that never leaves the two people. It is the password of a PAKE, a password-authenticated key exchange that binds the two ends. Someone in the middle gets one guess in 10,000, and a wrong guess fails visibly on both ends.
- **The public server does three things only:** it offers the download, serves the page a link opens, and **looks up** a routing part. A lookup returns the owner's session key and the Nostr relays it listens on. The server never sees the secret or a signalling message. The lookup endpoint already exists in today's relay (`POST /api/lookup`; HANDOFF.md §4.6).
- **Signalling goes over Nostr relays.** It is gift-wrapped and encrypted to the other end under keys made for that session. A Nostr relay learns only that some key received something, and when and how much.
- **Abuse limits stay where requests arrive.** The lookup keeps the per-origin throttle and the registration cap. The PAKE bounds guessing the secret.

So the decentralized "grouping" is the Nostr relay network. It is not a federation of Chirp relays. Lookups run by different operators don't federate either: a Chirp registers with one lookup, and the person helping it must use the same one.

## Self-hosting

Self-hosting keeps working with zero restrictions:

- **Today:** run your own `chirp-relay` ([docs/relay.md](https://github.com/barahn/chirp/blob/develop/docs/relay.md)), and point both Chirps at it.
- **With the blind design:** run your own lookup and, if you want, your own Nostr relay.
- **The current relay stays available** for anyone who prefers a single server they trust.

| | Today's relay | Blind design (planned) |
| --- | --- | --- |
| Sees the codes | Yes, all six digits | Only the routing part |
| Carries signalling | Yes | No. Nostr relays carry it, encrypted |
| Can impersonate an end | In principle, yes | No: the PAKE binds the ends |
| Shares state with other servers | No | No. The decentralization comes from Nostr |
| Fit for a public service | No | Yes, the goal |
