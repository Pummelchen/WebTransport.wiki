# Project Tracker

The tracker is split by library, so each page lists one library's work and nothing else:

- [[Project Tracker — Swift|Project-Tracker-Swift]] — the Swift package.
- [[Project Tracker — C99|Project-Tracker-C99]] — the portable C99 library under `C99/`.
- this page — the index, the conventions, and the work that belongs to neither library on its own.

**Current release: [1.5.0](https://github.com/Pummelchen/WebTransport/releases/tag/1.5.0)**,
published 17 September 2026 from `94a1997`, carrying both libraries as one artifact each with a
`.sha256` beside it. It holds the third audit pass's fixes, several of them wire-visible — the
Retry Integrity Tag and its verifying decode, the ignorable stream types, the received-SETTINGS
validation — and the C99 tools' flow-control negotiation.

Last reviewed: 17 September 2026. **Every table lists open work only.** A closed row is deleted from
its table rather than annotated, so the repository carries no entry for finished work at all. Today
that is three open rows on this page, three on the Swift page and five on the C99 page -- eleven in all.

## How to use these pages

These three pages are the **only** project tracker for the repository. If a second list of tasks
ever appears elsewhere, these win and the other one should be folded in.

- **Where a row goes.** A row lives on the page of the library it is about. A row about neither
  library on its own — the interop host, a release — lives on this page, in *Repository-wide work*.
- **Numbering.** Every item has a stable reference that never changes once assigned, so a commit
  message, an issue, or a review comment can point at one row and stay correct.
  - `#N` — a GitHub issue number, where one exists.
  - `WT-N` — a tracker-local item with no issue yet. Work discovered while doing something else is
    recorded here first and filed as an issue later if it warrants one; the `WT-N` reference stays
    valid either way.
  - Numbers are never reused and never renumbered. A closed row keeps its number; nothing takes it.
- **A table lists open work only.** `open` is the status a live row carries, and a settled row is
  deleted from the table rather than annotated. The `status` column therefore distinguishes the
  *kind* of open work where it helps (`open`, `open (XAIOS side)`), not finished from unfinished.
- **Where closed work is recorded.** Not here. A row that closes is deleted from its table, and what
  it was and how it closed is kept in (a) the git history of the page it left, and (b) the
  repository's git history. The audits' working material — their ledgers, per-area findings and
  reports — is not kept in the tree, so a later audit reads the code rather than a finished pass:
  `git log --all --diff-filter=D -- AUDIT` finds it, and the closure commits are named in
  that release's notes. Keeping a narrative of finished work on these pages is how a live row gets missed.
- **Unknown problems belong here too.** Anything noted but not understood — a suspicion that could
  not be reproduced, a behaviour that looks wrong but has no trigger yet — gets a row and a number.
  A suspicion recorded is cheap; a suspicion forgotten is re-discovered later at full cost.
- Severity follows the repository label scheme: **P0** blocks a release or breaks core
  functionality or creates a security risk, **P1** is required for MVP or release readiness,
  **P2** is important but not blocking, **P3** is polish or hardening.
- **The wiki has no CI**, so these are conventions rather than checked invariants.

## Repository-wide work

| Ref | Status | Severity | Area | Item | Notes |
| --- | --- | --- | --- | --- | --- |
| WT-196 | open | P1 | infra, interop | **The interop environment reproduces 5 of 7 proofs, not 7.** The certificate half is fixed: Caddy obtains and auto-renews the Let's Encrypt certificate for `pummelchen.91.99.176.243.nip.io`, the ten `wt-*`/`wt2-*` peers serve it, and the 17 September 2026 re-run is 5 of 7 with every passing proof under `--trust system`. `erlang-webtransport` fails `status=trust` while the other four accept the same certificate files. The peers read copies, so a renewal leaves them stale. | **Fixed.** `/var/caddy/projects/webtransport-interop.caddy` (pulled in by `/var/caddy/Caddyfile` via `import projects/*.caddy`) makes the port-80 Caddy obtain and auto-renew the certificate -- ECDSA P-256, valid to 15 December 2026, fingerprint `B1:D4:9D:1A:90:15:2A:4C:D5:87:67:EE:04:28:77:F9:29:14:E9:03:C4:A0:69:4C:62:33:36:1A:74:26:11:0B` -- the ten peers run, and the re-run recorded in this checkout reproduces 5 of 7 (`C99/out/vps-interop/summary.json`; `erlang-stream.json` and `erlang-datagram.json` are both `status=trust` with `handshakeState=failed`). The two paths the peers mount -- `/etc/letsencrypt/live/pummelchen.91.99.176.243.nip.io/` for the long-running `wt-*` set and `/var/wt-c99-interop/certs/` for `wt2-*` -- are byte-identical copies of Caddy's own store at `/var/caddy/data/caddy/certificates/acme-v02.api.letsencrypt.org-directory/pummelchen.91.99.176.243.nip.io/`, not the store itself. **Remaining, in the order to take it: (a)** the erlang peer's trust failure. Key type is excluded -- an RSA certificate made the *other four* fail (0/7) -- so it is that peer's own TLS/trust handling; next step is to run it in the foreground with TLS debug and check whether its image wants a separate CA bundle beside `CERTFILE`/`KEYFILE`. **(b)** A renewal sync: Caddy renews automatically but nothing copies on renewal, so a script plus a `cron.d` entry must copy to both paths on fingerprint change and restart the peers, or the environment goes stale at the next renewal (about 60 days). **(c)** One `quinn stream` timeout in a re-run this session, unexplained; the final proof set has `quinn-stream` passing on its first attempt and `quinn-datagram` retrying to four. **Documentation consequence:** the READMEs already state 5 of 7, so the only repository document still contradicting the run is `C99/IMPLEMENTATION_PLAN.md`'s Definition-of-Done audit, which still adjudicates the interop criterion **met** with "all seven Phase 11 proofs" -- filed as `WT-256`. |
| WT-254 | open | P2 | infra, interop | **The interop certificate's Caddy import is host-local and unversioned.** `/var/caddy/projects/webtransport-interop.caddy` is the file `/var/caddy/Caddyfile` pulls in with `import projects/*.caddy`, and it is the only thing that makes the peers' Let's Encrypt certificate obtainable and renewable -- yet it exists on `91.99.176.243` and nowhere else. | Found while verifying `WT-196`. The file is 597 bytes, owned `caddy:caddy`, and its own comment already carries the RSA experiment's conclusion. Nothing in this repository records that it exists or what it must contain, so a host rebuild -- or a re-deploy of the edge Caddy configuration from its own repository, which the master Caddyfile's header says must never rewrite a project's entries -- loses the certificate path and the interop environment goes dark again. The fix is to keep the file (or an equivalent) with the interop material the repository already carries under `C99/tests/interop/` and have the host documentation name it. |
| WT-255 | open | P2 | infra, interop | **The ten-peer interop deployment is host-local too, and only half recorded.** The long-running `wt-*` set (ports 54001/54002/54003/54005/54007, mounting `/etc/letsencrypt`) was started by hand and no script -- here or on the host -- starts it; the `wt2-*` set (ports 55501-55505 on the `wt-matrix` network, mounting `/var/wt-c99-interop/certs`) is recreated by `Swift/.build/reset-peers.sh`, which `.gitignore` excludes. | Found while verifying `WT-196`. `C99/tests/interop/peer/` keeps the two peer patches and the aioquic Dockerfile, and `C99/README.md` names `WEBTRANSPORT_VPS_INTEROP_RESET`, but the command that variable names has no in-repository implementation: `run-vps-third-party-interop.sh` only reads it, and the script that satisfies it is the gitignored `Swift/.build/reset-peers.sh`. The peer images (`wt-py`, `wt2-quinn:datagram`, `wt-quiche`, `wt-h3`, `wt2-erlang:chain2`), the static `wt-matrix` subnet and the two certificate mount paths exist only on the host and in that file, so a fresh clone cannot rebuild the environment. The certificate *sync* half is `WT-196`(b); this row is the deployment itself. |

Nothing else on this page is open.
