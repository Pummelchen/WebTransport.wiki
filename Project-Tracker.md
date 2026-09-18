# Project Tracker

The tracker is split by library, so each page lists one library's work and nothing else:

- [[Project Tracker — Swift|Project-Tracker-Swift]] — the Swift package.
- [[Project Tracker — C99|Project-Tracker-C99]] — the portable C99 library under `C99/`.
- this page — the index, the conventions, and the work that belongs to neither library on its own.

Last reviewed: 18 September 2026.

## How to use these pages

These three pages are the **only** project tracker for the repository. If a second list of tasks
appears anywhere else, these win and the other one is folded in.

- **Where a row goes.** A row lives on the page of the library it is about. A row about neither
  library on its own — the interop host, a release, an audit — lives on this page, in
  *Repository-wide work*.
- **Numbering.** Every item has a stable reference that never changes once assigned, so a commit
  message, an issue or a review comment can point at one row and stay correct.
  - `#N` — a GitHub issue number, where one exists.
  - `WT-N` — a tracker-local item with no issue yet. Work discovered while doing something else is
    recorded here first and filed as an issue later if it warrants one; the `WT-N` reference stays
    valid either way.
  - Numbers are never reused and never renumbered.
- **A table lists open work only.** A settled row is deleted from the table rather than annotated,
  so the `status` column distinguishes the *kind* of open work (`open`, `open (owner decision)`)
  and not finished from unfinished. Closed work is kept in this page's git history and in the
  repository's history, never as a narrative here: a narrative of finished work is how a live row
  gets missed.
- **An audit is not a second tracker.** An audit carries its own ledger while it runs -- the
  pre-production audit's was `AUDIT/ledger.json` on its branch, and it was committed and then
  removed once its work was done, because a table of findings reads as open work to anyone who
  does not check the status field. Its **open** items were folded into these tables first, and
  its closed ones live in the git history. An audit that leaves work behind puts it here.
- **Unknown problems belong here too.** Anything noted but not understood — a suspicion that could
  not be reproduced, a behaviour that looks wrong but has no trigger yet — gets a row and a number.
  A suspicion recorded is cheap; a suspicion forgotten is re-discovered later at full cost.
- Severity follows the repository label scheme: **P0** blocks a release or breaks core
  functionality or creates a security risk, **P1** is required for MVP or release readiness, **P2**
  is important but not blocking, **P3** is polish or hardening.
- **The wiki has no CI**, so these are conventions rather than checked invariants.

## Repository-wide work

| Ref | Status | Severity | Area | Item | Notes |
| --- | --- | --- | --- | --- | --- |

Nothing is open on this page.
