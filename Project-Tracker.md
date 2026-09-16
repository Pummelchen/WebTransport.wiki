# Project Tracker

The tracker is split by library, so each page lists one library's work and nothing else:

- [[Project Tracker — Swift|Project-Tracker-Swift]] — the Swift package.
- [[Project Tracker — C99|Project-Tracker-C99]] — the portable C99 library under `C99/`.
- this page — the index, the conventions, and the work that belongs to neither library on its own.

**Current release: [1.4.0](https://github.com/Pummelchen/WebTransport/releases/tag/1.4.0)**,
published 16 September 2026 from `509fa91`, carrying both libraries as one artifact each with a
`.sha256` beside it. It holds the pre-production audit's fixes, the receive-only
unidirectional-stream API, and the single-sourced version (`VERSION`, mirrored in the C99 header
and in `WebTransportVersion.swift`).

Last updated: 16 September 2026. **Every table lists open work only.** A closed row is deleted from
its table rather than annotated, so the repository carries no entry for finished work at all — the
state the third audit pass left it in: three open rows on the Swift page, four on the C99 page, one
here.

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
  repository's git history. The audits' own working material — their ledgers, per-area findings and
  reports — was removed from the tree once every result had been processed, so that a later audit reads
  the code rather than a finished pass: `git log --all --diff-filter=D -- AUDIT` finds it, and the
  closure commits are named in `CHANGELOG.md`. Keeping a narrative of finished work on these pages is
  how a live row gets missed.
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
| WT-196 | open | P1 | infra, interop | The VPS interop peers are on a certificate that expires **18 September 2026**, and their certificate files no longer exist on the host. | **New, found while running the matrix.** All five containers mount `/etc/letsencrypt`, which is a symlink to `/var/minecraftai/web/letsencrypt` — a path that no longer exists — so the peers hold their certificates only in memory from startup and **cannot be restarted or renewed**: a restart fails on a missing `fullchain.pem`. The leaf is `CN=pummelchen.91.99.176.243.nip.io`, issued 20 June 2026, expiring 18 September 2026, so the whole environment goes dark in days. Rebuilding it needs the certificate restored (or new peers provisioned) before any further VPS matrix work. |

Nothing else on this page is open.
