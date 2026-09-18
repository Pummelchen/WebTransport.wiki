# Project Tracker — Swift

The work list for the **Swift package**. The portable C99 library has
[[its own tracker|Project-Tracker-C99]], and the repository-wide rows and the conventions —
numbering, severity, where closed work is recorded — are on [[the tracker|Project-Tracker]].

This page lists **open work only**. A row that closes is deleted from the table; its number is
never reused and the row's text stays in this page's git history. The library's finished history
lives in the GitHub issues, the release notes and the repository's git history — not here.

Last reviewed: 18 September 2026.

## Open work

| Ref | Status | Severity | Area | Item | Notes |
| --- | --- | --- | --- | --- | --- |
| WT-266 | open | P3 | Structure | Restructure the larger Swift files so their parts can move | `WebTransportNetworkSession`, `QPACK`, `WebTransportQUICServer` and `LibrarySmokeClientScenarios` are over the 500-code-line guideline and cannot be split mechanically: their methods are extensions over file-private state, and moving one means widening `private` to `internal`, which trades an encapsulated invariant for a line count. Measured rather than assumed -- `WebTransportQUICServer` has 17 functions against 35 private members and every one touches private state. The fix is to extract cohesive *components* as their own types, so the private state travels with the code that owns it, rather than to move methods between files. `AGENTS.md` records the same decision from the build side. |

Nothing is open on this page.
