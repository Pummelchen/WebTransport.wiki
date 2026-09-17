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
that is one open row on this page, three on the Swift page and four on the C99 page.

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
| WT-196 | open | P1 | infra, interop | **The interop environment reproduces 5 of 7 proofs, not 7.** The erlang peer fails `status=trust` while the other four accept the same certificate files, and the certificate the peers read is a copy, so a renewal would leave them stale. | **Certificate half fixed 16 September 2026 (after the 1.5.0 cut is the next stage).** `/var/caddy/projects/webtransport-interop.caddy` makes the port-80 Caddy obtain and auto-renew a Let's Encrypt certificate for `pummelchen.91.99.176.243.nip.io` (valid to 15 December 2026), the ten `wt-*`/`wt2-*` peers were restarted with it -- the first time they could be restarted at all since the old certificate was lost -- and the proofs went from a dark environment to **5/7**. Remaining, in order: **(a)** the erlang peer's trust failure. An RSA certificate was tried to test the obvious theory and made the *other four* fail (0/7), so key type is ruled out and it is that peer's own TLS/trust handling -- next step is to run it in the foreground with TLS debug and check whether its image wants a separate CA bundle beside `CERTFILE`/`KEYFILE`. **(b)** A renewal sync: caddy renews automatically but the peers read copies at `/etc/letsencrypt/live/pummelchen.91.99.176.243.nip.io/` and `/var/wt-c99-interop/certs/`, so a small script plus a `cron.d` entry must copy on fingerprint change and restart the peers, or this breaks again in about 60 days. **(c)** `quinn stream` timed out once in four runs, unexplained. **Documentation consequence:** the README's and `C99/README.md`'s "seven Phase 11 proofs" claim is not reproducible until (a) is fixed, and the 1.5.0 release notes say 5 of 7 accordingly. |

Nothing else on this page is open.
