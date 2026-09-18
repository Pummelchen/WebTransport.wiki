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
| WT-265 | open | P3 | QPACK | Wire the dynamic table in, in both directions | The codecs exist and are tested -- `wt_qpack_encoder_stream_apply`, the `wt_qpack_decoder_stream_*` writers and the `wt_qpack_encoder_state_*` state -- but no production path calls them: the endpoint advertises no capacity, so the decoder table is always empty and `decoder_insert_count` is never advanced, and the outbound encoder writes literal-name lines only, with no static indexing and no Huffman coding. **What is missing is an API before it is logic**: the endpoint has `wt_http3_endpoint_on_uni_stream` (the type prefix) and `..._on_uni_stream_end`, and no way to hand it a unidirectional stream's payload bytes at all, so the peer's encoder stream cannot reach it. Wiring the table therefore means a new endpoint entry point for uni-stream data, buffering partial instructions across chunks, advertising `SETTINGS_QPACK_MAX_TABLE_CAPACITY`, generating the decoder-stream acknowledgements on a path that can write them, and the callers above the endpoint that must deliver and send those bytes -- then re-running the interop proofs, because a peer starts using the table as soon as a capacity is advertised. Leaving it is **conformant** -- a peer must not use a table this endpoint does not grant -- so the cost today is wire efficiency, not correctness. **The receive half is close**: the endpoint already holds `decoder_table`, `decoder_insert_count` and `decoder_capacity_set`, `wt_qpack_encoder_stream_apply` applies one instruction from a cursor, and `wt_http3_endpoint_on_uni_stream` already reports `out_consumed` so leftover bytes can stay with the caller -- no internal buffer is needed. **The acknowledgements are the hard part**: section 4.4.1 wants a Section Acknowledgment for every decoded section that referenced the dynamic table, and the endpoint only knows that during decode, so emitting it needs per-endpoint pending state (a new field in the public `wt_http3_endpoint_t`, hence a `WT_ABI_VERSION` bump) or a change to the `on_*_headers` signatures. **The send half is larger**: `wt_qpack_encoder_state_*` into `write_headers`, our own encoder stream, and the peer's decoder-stream acknowledgements -- today the header says outright that nothing this encoder writes references the dynamic table. It is a feature project rather than a wiring job, and it changes wire behaviour, so the interop proofs have to be re-run with it. Surfaced by the pre-production audit (`AUD-0027`), which made the enabling call refuse a capacity it could not honour instead of accepting one. |

Nothing else on this page is open.
