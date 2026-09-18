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
| WT-262 | open | P2 | swift, transport, certificates | `.pkcs12` identity resolution fails with `OSStatus -26276` on a host with no unlocked default keychain: `SecPKCS12Import` decodes the bundle and then files the identity into the default keychain, and the library passes no `kSecImportToMemoryOnly`, so a headless server or a CI job without a login session cannot use a `.pkcs12` identity at all. | Found while running the 1.5.1 release gates on a session whose login keychain is locked. Two tests failed with `-26276` — `pkcs12WithRSAIdentityStillResolvesAfterTheExceptionBoundary` and the WT-261 suite's "a matching name is not accepted without a trusted anchor" — and a direct probe of the RSA fixture showed the passphrase-only call returning `status=-26276 items=1` where the same call with `kSecImportToMemoryOnly` returns `status=0`; both tests pass once a temporary unlocked keychain is the default, so the failure is the environment and the limit is real. The public API offers no memory-only import, so the workaround is an unlocked keychain or `.certificateChain`; recorded in [[Known Limitations|Known-Limitations]] rather than worked around in the test, because a test that sets the option would stop proving the shipped path. |

`WT-262` is the only open row on this page: a capability gap for headless deployment, not a defect in what the API promises when a keychain is available.

`WT-261` closed in `07a06a8`: **the client now verifies the server's certificate against the CONFIGURED
`authority`**, so `connect(to: 91.99.176.243, authority: "pummelchen.91.99.176.243.nip.io")` completes the handshake
where it used to fail one, and a name the certificate does not carry is still refused. The fix changes one input to
the framework's own check instead of adding a check of its own: when the authority names a different host than the
one dialled, the client installs `QUIC.tls.certificateValidator` and evaluates the platform's chain for that name
with `SecPolicyCreateSSL` and the platform's own anchors, so nothing about *who* is trusted changes — only which
name the certificate has to prove — and when the two agree the framework's validation is untouched. Measured against
the five VPS peers with the address and the authority deliberately separated: **7 of 7**, dialling `91.99.176.243`
for a certificate that carries only the nip.io name, every proof on its first attempt; `--authority
wrong.example.com` and the old behaviour of validating the dialled address are both refused, with the peer logging a
TLS alert error (`0x12E` and `0x12A`). The runner now takes `WEBTRANSPORT_VPS_INTEROP_ADDRESS` and
`WEBTRANSPORT_VPS_INTEROP_AUTHORITY` as two variables, matching the C99 runner, because the split is what the suite
should exercise rather than what it works around. The row's second half is not tracker work: **SNI itself still
cannot be set**, so a server that picks its certificate from SNI presents its default one, and that bound is
recorded in [[Known Limitations]].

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
