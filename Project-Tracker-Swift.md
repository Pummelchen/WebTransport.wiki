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
| WT-264 | open (owner decision) | P2 | Swift build | Enforce `-require-explicit-sendable` in the build configuration rather than per invocation | The standard asks for it in the build configuration; today it is passed on the command line in CI only. The one SwiftPM mechanism that would put it in the manifest (`unsafeFlags`) makes the package unusable as a version-based dependency, so the choice between the three recorded options is the owner's. From `AUD-0008`; no issue filed. |

Nothing else on this page is open.
