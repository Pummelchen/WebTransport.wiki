# Project Tracker — C99

The work list for the **portable C99 library** under `C99/`. Its `WT-` numbering is the C99
plan's. The Swift package has [[its own tracker|Project-Tracker-Swift]], and the repository-wide
rows and the conventions — numbering, severity, where closed work is recorded — are on
[[the tracker|Project-Tracker]].

This page lists **open work only**. A row that closes is deleted from the table; its number is
never reused and the row's text stays in this page's git history. What the C99 tree is and what it
has finished is in `C99/README.md`, `C99/IMPLEMENTATION_PLAN.md`, `C99/docs/COMPLIANCE-MATRIX.md`
and the releases — not here.

Last reviewed: 18 September 2026.

## Open work

| Ref | Status | Severity | Area | Item | Notes |
| --- | --- | --- | --- | --- | --- |
| WT-265 | open | P3 | QPACK | Wire the dynamic table in, in both directions | The codecs exist and are tested — `wt_qpack_encoder_stream_apply`, the `wt_qpack_decoder_stream_*` writers and the `wt_qpack_encoder_state_*` state — but no production path calls them. The endpoint advertises no table capacity, so the decoder table is always empty and `decoder_insert_count` is never advanced, and the outbound encoder writes literal-name lines only, with no static indexing and no Huffman coding. Enabling it means advertising a capacity, parsing the peer's encoder stream into the table, sending the decoder-stream acknowledgements, and choosing what the sending side indexes. Not enabling it is **conformant** — a peer must not use a table this endpoint does not grant — so this is efficiency and completeness rather than correctness. Surfaced by the pre-production audit (`AUD-0027`), which made the enabling call refuse a capacity it could not honour instead of accepting one. |

Nothing else on this page is open.
