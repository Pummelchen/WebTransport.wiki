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
| WT-266 | open | P3 | Structure | Restructure the larger Swift files so their parts can move | **Investigated, and the mechanical part is done.** `WebTransportQUICServer+Serving.swift` was extracted in 396ea11: `serveOne`, both private echo helpers and the private static they use were all declared in one extension and called nowhere else, so the cluster moved intact and every member stayed private (947 -> 875 lines, 703 -> 631 code; build clean, 394 tests, 0 failures). **The rest cannot be moved the same way, established by analysis rather than assumed.** `WebTransportQUICServer`: seven methods touch no state outside the admission cluster, but five are called from the two methods that *do* need the shared state, so they are not a closed set. `QPACK`: the encoder/decoder stream-instruction codec is a closed set by *callers*, but not by *dependencies* -- it calls `decodePrefixedInteger`, `decodeStringLiteral` and `checkedLength`, which the field-line decoders that stay behind also call, so moving it means making those three helpers module-internal. `WebTransportNetworkSession`: all five extensions touch type-private state. **What is left is a design change, not an extraction**: a type owning the configuration the server's extensions read off it, and a home for the shared decode helpers that is not file scope. Both are worth doing together or not at all. |

Nothing is open on this page.
