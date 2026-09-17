# Project Tracker — C99

The work list for the **portable C99 library** under `C99/`. This is the oldest part of the
tracker: its `WT-` numbering is the C99 plan's. The Swift package has
[[its own tracker|Project-Tracker-Swift]], and the repository-wide row and the conventions —
numbering, severity, where closed work is recorded — are on [[the tracker|Project-Tracker]].

This page lists **open work only**. A row that closes is deleted from the table; its number is
never reused and the row's text stays in this page's git history. What the C99 tree is and what it
has finished is in `C99/README.md`, `C99/IMPLEMENTATION_PLAN.md`, `C99/docs/COMPLIANCE-MATRIX.md`
and the releases — not here.

## Open work

| Ref | Status | Severity | Area | Item | Notes |
| --- | --- | --- | --- | --- | --- |

Nothing else on this page is open.

`WT-260` closed in `1810f0c` (the two jobs) and `c15886e` (the mingw scope fix): **MSVC and Clang-CL now run the whole
C99 suite in CI**, so the plan's Phase 12 matrix is complete on every platform and every compiler it names. The
dispatch-only probe that made them pass found seven defects, none of which gcc or clang on POSIX can report: a static
archive and a DLL import library claiming one file name (`webtransport.lib`, which Ninja refuses); an uninitialized
`const` array (C99 6.7.9p3, MSVC's C4132); the MSVC CRT's deprecation of portable C (`getenv`, `fopen`, `strdup`),
answered once with `_CRT_SECURE_NO_WARNINGS`/`_CRT_NONSTDC_NO_DEPRECATE`; a libFuzzer probe that applied
`-fsanitize=fuzzer,address` but tested only `-fsanitize=fuzzer` -- and whose MSVC run looked like a success because
`cl` reads `-o <file>` as its own `/o`; a DLL that exported nothing, because mingw's `--export-all-symbols` had been
exporting everything by accident of the toolchain; a DATA symbol whose consumer needs `dllimport`; and a corpus
helper that is unused where the corpus is compiled out. The same property that fixed MSVC broke both mingw legs
until it was scoped away from them, which is recorded in the CMake where it is set. The paragraphs below record what
closed and how.

`WT-153`, `WT-258` and `WT-259` closed in `108acac`. `WT-153` wanted a second independent client against
`wt-server-c99`, and there is one now: quic-go 0.60.0 with webtransport-go 0.11.0
(`C99/tests/interop/peer/go-client/`), built as a container image and driven by
`C99/scripts/run-container-interop-server.sh` beside pywebtransport/aioquic. A different language, a different
QUIC stack and a different WebTransport layer, which is the point -- one client is not a matrix. Both complete a
session, exchange the message in both directions, and the server reads the peer's close capsule.

That client found `WT-258` on its first run: quic-go's first Initial selects a **zero-length connection ID**,
which RFC 9000 section 5.1 allows ("a zero-length connection ID can be used when a connection ID is not needed to
route to the correct endpoint", with section 5.1.1 adding that "a zero-length Destination Connection ID field is
used in all packets sent toward such an endpoint over any network path"), and the listener required a non-empty
Source Connection ID before it would learn the peer -- so it dropped every datagram from such a client and
reported only a timeout. The relay capture of the first datagram (source length byte `0x00`) is what named it.
The listener now requires only the DESTINATION connection ID, which section 7.3 makes mandatory and which the
client validates back as `original_destination_connection_id`, and `test_quic_packet` pins the codec half.

Running it also exposed two defects in the harness itself, `WT-259`: both container runners built the tools from
`tests/interop/client/Dockerfile` with `C99/` as the context, where the lockstep gate's `../VERSION` does not
exist, so neither could have built since that gate landed; and the client-direction runner never passed
`--upgrade-token`, so the client offered the draft-16 `webtransport-h3` to peers that predate the rename and every
one of them refused the CONNECT. Both runners pass again.

`WT-249` (the C99 half) and `WT-257` closed in `eb2a3f2`. `WT-249` is the row the Swift page carried as `SWAUD-6`: RFC 9297 §3.1 makes the capsule protocol the contents of a request's data stream and RFC 9114 §4.4 permits only `DATA` frames on the stream that carried `CONNECT`, so a capsule's type and length written straight to the stream are the header of an unknown frame type that §9 requires the peer to ignore. The C99 tree now frames both ways — the marked `CONNECT` stream is framed like any other and a `DATA` frame's payload goes to the session's capsule walk (`deliver_frame_payload` skips an unknown frame and refuses a known non-`DATA` one with `H3_FRAME_UNEXPECTED`), and every sender wraps its capsule with `wt_http3_frame_data_writer`/`wt_http3_frame_wrap_data_in_place`, including the public `wt_session_write_drain`/`write_close`, which now return the bytes that go on the stream rather than the capsule alone.

Testing the framing found `WT-257`: the tools' capsule bound was applied per *delivery* rather than per *capsule*, so a close carrying the draft's maximum 1024-byte reason (1032 bytes of capsule) closed the connection with `H3_EXCESSIVE_LOAD`, and so did any `DATA` frame carrying more than the buffer of smaller capsules. It was reproduced before the fix (`refused=1, error=0x107, serverClosed=1`), then fixed by taking a delivery in pieces and sizing the buffer to clear the draft's largest capsule; both halves are pinned by new conformance scenarios, which take the suite from 55 to 57. The interop suite is **7 of 7** again on the fixed tree (`C99/out/vps-interop/summary.json`), every proof on its first attempt.

Three rows closed since the review, each with evidence
rather than a promise: `WT-223` (a FreeBSD CI job) in `317e8a6` -- the leg boots FreeBSD in a
VM and is green in run 35172161273, so a FreeBSD-only regression can now fail a pull request;
`WT-253` (the packaging scripts never cleared their install directory, so a version bump could
ship the previous library) in `bdd4989`, reproduced first with a planted 1.4.0 dylib; and
`WT-256` (the plan's Definition-of-Done audit was stale while `score-matrix.sh` printed it as
current) also in `bdd4989`, which now reads 39 of 40 draft-16 requirements and 9 of 9 criteria
met, the interop criterion met again at 7 of 7 proofs (`WT-196`, closed in `3de080b`). `WT-252` was closed in `46beb14`: the CLI tools now advertise the three
flow-control settings and ignore flow-control capsules unless both sides did, which is what draft-16 section
5.1 requires -- and they kept the end-to-end grant coverage rather than being made correct by being made
useless. `WT-251` was closed in `2cfe521`: it asked what consumes the peer's
HTTP/3 SETTINGS payload, the investigation showed the tools deliberately never negotiate session flow
control (draft-16 section 5.1 requires it only for a connection shared by several sessions, and they
serve one), and the probe that question prompted found the real defect next to it -- a received SETTINGS
payload was never validated, so a duplicate identifier was accepted where RFC 9114 section 7.2.4 makes it
H3_SETTINGS_ERROR. The control machine validates it now.

`WT-39` is fixed on the XAIOS side and landed there as **`18a598c`**: TCP and UDP now have separate
listener pools (`kernel/runtime/network_stack_listener.h`: `NETWORK_MAX_TCP_LISTENERS` 16,
`NETWORK_MAX_UDP_LISTENERS` = `NETWORK_UDP_FLOWS` = 32, behind the module's existing flat slot index),
so neither protocol's ceiling spends the other's rows. What remained after B-78 fixed the silent half
was exactly that shared table. The gate that pins it, `tests/scripts/qemu-datagram-ephemeral-port-gate.py`,
failed on the old kernel -- "the kernel handed out 13 datagram sockets before refusing ... the two
protocols still share one listener table and whichever fills first is the other's ceiling" -- and passes
now: the kernel names 32 datagram sockets, refuses the next, and a TCP listener registers beside the full
datagram pool, with `/bin/netsocktest` asserting the same and a boot self-test driving both pools to the
bound and one past. `.bss` grows by 144 KiB exactly (the second pool); no kernel-user structure or
shared-memory layout moved, and both ABI gates pass. The first attempt was made against a checkout 174
commits behind, and the fix was re-applied to the current tree, where a refactor had moved the registry
into `network_stack_listener.c` and carried the defect with it.
