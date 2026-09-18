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
| WT-266 | open | P3 | Structure | Restructure the larger Swift files so their parts can move | **Two of the four are done and under the guideline.** `WebTransportQUICServer` 703 -> 418 code lines and `QPACK` 566 -> 374, by extracting components that own what they use: `WebTransportServerRequestHandling`, `WebTransportServerSessionSetup`, `WebTransportQUICServer+Serving`, `QPACKPrimitives`, `QPACK+StreamInstructions` (commits 396ea11, 03bf89a, b627ff9, be7719f). No class's `private` state was widened; the access levels that changed are two data types and three helper functions crossing a file boundary, none of which carries an invariant. All four Swift gates green at every commit: build, `swift format lint --strict`, `swiftlint --strict`, 394 tests 0 failures. **QPACK's blocker turned out to be movable rather than fatal**: the three file-scope private decode helpers became module-internal functions in a file of their own, which left every call site unchanged -- a private and an internal function differ only in which files can see it. **Two remain, for different reasons.** `WebTransportNetworkSession` (584) has extensions that are public API over three shared private members, so moving them changes the public API that the compatibility gate checks, or widens the state. `LibrarySmokeClientScenarios` (772) is one extension with a single ~700-line scenario function: decomposable by extracting steps, but a different kind of work, and in smoke-test support rather than library code. |

Nothing is open on this page.
