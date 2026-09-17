# Project Tracker — Swift

The work list for the **Swift package** of this repository. The portable C99 library has
[[its own tracker|Project-Tracker-C99]], and the repository-wide row and the conventions —
numbering, severity, where closed work is recorded — are on [[the tracker|Project-Tracker]].

This page lists **open work only**. A row that closes is deleted from the table; its number is
never reused and the row's text stays in this page's git history. Most of the Swift library's
history is not here at all: it lives in the GitHub issues, in the release notes published
with each release, and in the repository's git history.
This page holds what the tracker's numbering covers — the defects and open questions on the runtime
and wire path.

## Open work

| Ref | Status | Severity | Area | Item | Notes |
| --- | --- | --- | --- | --- | --- |
| WT-85 | open | P2 | swift, transport | A cleanly closed session leaves its QUIC connection to Network.framework: a started `NetworkConnection` cannot be cancelled — the Swift `Network` API exposes no `cancel()` — so both peers keep the connection until the peer closes it or QUIC's idle timeout expires. | Recorded while fixing the listener ceiling (`WT-84`), and re-measured in `WebTransportConnectionReleaseTests` rather than argued. `cancel()` really is absent: the macOS 26, 26.5 and 27 and the iPhoneOS 27.0 interfaces declare it only on the legacy `NW*` classes, and `NetworkConnection<QUIC>.cancel()` fails to typecheck. **The obstacle is not the missing API, though.** Writing `applicationError` — the only close-shaped property Apple documents — stores the code and leaves the connection `.ready`, so it does not end it; `close()` sends WT_CLOSE_SESSION and leaves BOTH connections `.ready` after 1.5 s, which is this row; and dropping the session cancels its tasks, after which the peer's connection fails within ~20–100 ms. So a release path DOES exist inside this package. What stops `close()` from using it is the close message itself: releasing the connection abandons whatever is still in flight on it, and what is in flight is the capsule carrying the peer the session's code and reason (draft-16 section 5.4). A close-time release therefore needs a bounded grace period for that capsule — a policy decision with a lossy-path trade-off, not a missing API. |

Nothing else on this page is open.

`WT-221` and `WT-249` closed in `1b5bf4c` (Swift; the C99 half of `WT-249` and a bounds defect the framing exposed followed in `eb2a3f2`).

`WT-249` was the third-pass audit's `SWAUD-6`, recorded as **suspected** rather than as a defect because no external peer had been reachable to settle it and the recorded interop run used the raw form. It is a defect, and it is settled from the documents and from the peers' own sources rather than from an opinion: RFC 9297 §3.1 defines a request's data stream as the bytes sent in `DATA` frames, §3.2 makes the capsule protocol the *contents* of that stream, and RFC 9114 §4.4 permits only `DATA` frames once `CONNECT` has completed — while `web-transport-proto`'s `Http3CapsuleReader` documents the same thing, `web-transport-quinn`'s `session.rs` says "wrap it in an HTTP/3 DATA frame", aioquic's `send_data` writes the `DATA` header, and Chromium's quiche writes it in `WriteOrBufferBody`. Interop had passed because a raw capsule TLV is byte-identical in shape to the header of an *unknown* frame type, which §9 requires a peer to ignore: every peer skipped the capsule in silence, the echo proof passed, and the flow-control credit or the close it carried was dropped without a word — in both directions. Swift now writes each capsule inside a `DATA` frame and reads `DATA` payloads, concatenated across frame boundaries and moved through in chunks so a huge announced frame is never buffered whole, skipping an unknown frame and reporting a known non-`DATA` one as `H3_FRAME_UNEXPECTED`.

`WT-221` closes as a documented limitation rather than a fix. The loss is Network.framework's inbound stream delivery on a saturated receiver (13 of 1600 connections in a standalone harness, with every core loaded); the dropped stream is not resent, so a longer deadline cannot recover it, and no other stream has to arrive for the drop to become observable, so the deadline is the earliest honest signal. The runtime names it `WebTransportNetworkRuntimeError.peerControlStreamNotDelivered` with the remedy (a fresh connection), a regression test pins the classification, and a 500-session probe on this machine saw 0 of 500 — the recorded reproductions stand and are what the row's note was closed on. The limitation is in [[Known Limitations|Known-Limitations]].
