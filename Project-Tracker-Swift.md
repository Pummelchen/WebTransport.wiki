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
| WT-261 | open | P3 | swift, transport, tests | The Swift client cannot dial an address whose name the server's certificate does not carry: `authority` is the CONNECT's `:authority` and nothing else, and the framework's `NetworkConnection` exposes no TLS server-name (or SNI) control, so connecting to an IP with a DNS-named certificate fails the handshake with a TLS `bad_certificate` alert while the C99 client completes it through its address/authority split. | Found while restoring the Swift VPS interop runner: its default host was the host's tailnet name, the certificate covers `pummelchen.91.99.176.243.nip.io`, and every proof failed with `Connection close received (code 0x12A, reason TLS alert error)` on the peer and a bare timeout on the client. Dialling the name the certificate carries is 7 of 7, which is the workaround and is now the runner's default (`cdf4983`). The capability itself needs a `certificateValidator` that evaluates the chain against the CONFIGURED name, and a test for that needs a trust policy this package does not have yet: the Swift client offers only `.systemTrust` and `.localDevelopmentSelfSigned`, so a self-signed fixture cannot be trusted explicitly. Full SNI control is unavailable in the new API either, so a name-based virtual host would still present its default certificate. |

`WT-261` is the only open row: a capability gap rather than a defect in what the API promises, with the workaround the interop runner now uses.

`WT-85` closed in the measurement-and-fix pair: the connection is released the moment the session's capsule reader
delivers the peer's `WT_CLOSE_SESSION` (or sees the peer end the CONNECT stream), which is a point with no delivery
risk — the capsule that must not be overtaken is the one that triggered the release — and cancelling the inbound
task is what closes the socket, measured at **50 ms** on the peer. So a clean close now ends both connections
promptly, including the closing side's, whose socket is gone with its peer's. What remains is a peer that does not
release: a third-party implementation may keep its connection open, the draft does not require it to close, and this
endpoint will not close its own on its own initiative because that would abandon its own close capsule — the one
carrying the session's code and reason. That is recorded in [[Known Limitations|Known-Limitations]] with the
workaround (drop the session), and the two measurements that produced the design — `applicationError` is not a
release path; dropping a session releases it — are pinned by `WebTransportConnectionReleaseTests`.

`WT-221` and `WT-249` closed in `1b5bf4c` (Swift; the C99 half of `WT-249` and a bounds defect the framing exposed followed in `eb2a3f2`).

`WT-249` was the third-pass audit's `SWAUD-6`, recorded as **suspected** rather than as a defect because no external peer had been reachable to settle it and the recorded interop run used the raw form. It is a defect, and it is settled from the documents and from the peers' own sources rather than from an opinion: RFC 9297 §3.1 defines a request's data stream as the bytes sent in `DATA` frames, §3.2 makes the capsule protocol the *contents* of that stream, and RFC 9114 §4.4 permits only `DATA` frames once `CONNECT` has completed — while `web-transport-proto`'s `Http3CapsuleReader` documents the same thing, `web-transport-quinn`'s `session.rs` says "wrap it in an HTTP/3 DATA frame", aioquic's `send_data` writes the `DATA` header, and Chromium's quiche writes it in `WriteOrBufferBody`. Interop had passed because a raw capsule TLV is byte-identical in shape to the header of an *unknown* frame type, which §9 requires a peer to ignore: every peer skipped the capsule in silence, the echo proof passed, and the flow-control credit or the close it carried was dropped without a word — in both directions. Swift now writes each capsule inside a `DATA` frame and reads `DATA` payloads, concatenated across frame boundaries and moved through in chunks so a huge announced frame is never buffered whole, skipping an unknown frame and reporting a known non-`DATA` one as `H3_FRAME_UNEXPECTED`.

`WT-221` closes as a documented limitation rather than a fix. The loss is Network.framework's inbound stream delivery on a saturated receiver (13 of 1600 connections in a standalone harness, with every core loaded); the dropped stream is not resent, so a longer deadline cannot recover it, and no other stream has to arrive for the drop to become observable, so the deadline is the earliest honest signal. The runtime names it `WebTransportNetworkRuntimeError.peerControlStreamNotDelivered` with the remedy (a fresh connection), a regression test pins the classification, and a 500-session probe on this machine saw 0 of 500 — the recorded reproductions stand and are what the row's note was closed on. The limitation is in [[Known Limitations|Known-Limitations]].
