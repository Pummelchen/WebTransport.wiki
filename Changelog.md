# Changelog

What changed in each released version, newest first. The repository's own `CHANGELOG.md` carries the full engineering record; this page is the reader-facing summary. Both libraries always carry the same version.

## [1.4.0](https://github.com/Pummelchen/WebTransport/releases/tag/1.4.0) — 16 September 2026

**The version is now single-sourced.** `VERSION` at the repository root is authoritative and mirrored in `C99/include/webtransport/version.h` and `Swift/Sources/WebTransport/WebTransportVersion.swift`. `./Swift/check-version-sync.sh` fails on a mismatch and the C99 CMake configure fails on the same one, so the two libraries always carry the same number. The C99 library moves from its pre-1.0 identity to 1.4.0. `WT_ABI_VERSION` did not move, and the protocol draft is a separate axis.

**One release carries both libraries.** `WebTransport 1.4.0` publishes one artifact per library under one tag, each with a `.sha256` beside it: the Swift archive holds the two CLIs; the C99 archive holds the static and shared libraries, the 64 installed public headers, the `find_package(webtransport_c99)` package and the three `wt-*-c99` tools.

**Pre-production audit fixes**, from an audit of both implementations. User-visible changes:

- New receive-only unidirectional-stream API: `WebTransportSession.acceptUnidirectionalStream(maximumInitialBytes:)` returns a `WebTransportUnidirectionalStream` with `id` and `receive(maximumBytes:)`. A stream whose prefix names a different session is refused with `sessionGone` before anything is registered.
- `datagramsAvailable` now follows `SETTINGS_H3_DATAGRAM` instead of being constant `true`.
- `receive(maximumBytes:)` honours its bound on a buffered initial payload.
- `maxConcurrentConnections` is `Int?`, so passing an explicit `16` is no longer the old sentinel value.
- The inbound-stream queue is bounded and refuses explicitly.
- Peer-controlled text is escaped in operator output through `WebTransportLogText.escaped(_:)`.
- The CONNECT-stream capsule reader is bounded: a peer could previously drive the process out of memory with one oversized `WT_CLOSE_SESSION`.
- HTTP/3 field values are validated, a stream half the endpoint does not own is no longer signalled, `FINAL_SIZE_ERROR` is reachable, and CRYPTO reassembly is linear and bounded.
- Adding a case to the public `WebTransportNetworkRuntimeError` enum needs a branch in an embedder's exhaustive `switch`. `WebTransportErrorSurface.publicDescription(for:)` now names each runtime condition instead of collapsing them, and deliberately omits the stream and connection numbers they carry.
- The conformance runner counts a scenario it could not attempt as `skipped` with its reason rather than as a failure. Outside a checkout the suite reports `passed=38 failed=0 skipped=2` and exits **3**; `WebTransportCLIConformanceStatus` is the three-state result and `--json` gains a top-level `skipped` plus a per-scenario `status`.

Also in this round: a connection the transport failed to establish is reported as `WebTransportNetworkRuntimeError.connectionEstablishmentFailed(role:domain:code:)` rather than as the framework's bare POSIX error, with `isTransientEstablishmentFailure` answering whether a fresh connection can clear it; and the repository gained a blocking secret/CVE scan and pinned, least-privilege workflow actions.

**Toolchain:** Swift 6.4 / Xcode 27.

## [1.3.8](https://github.com/Pummelchen/WebTransport/releases/tag/1.3.8) — 13 September 2026

A defect-fix release for issue #24. No wire-format changes and no public-API change.

A peer that ends an inbound stream before sending the bytes that stream has to begin with was reported as `QUICCodecError.truncated(needed: 1, available: 0)`, which reads like an internal truncation rather than a peer that is not following the protocol. It now raises `WebTransportNetworkRuntimeError.peerClosedStreamWithoutData(streamID:)` on the request stream, an inbound WebTransport stream, the peer's HTTP/3 control stream and the CONNECT response. A read that returns no bytes while the stream is still open is waited out, so "nothing yet" and "the peer is done" cannot be confused.

## [1.3.7](https://github.com/Pummelchen/WebTransport/releases/tag/1.3.7) — 13 September 2026

A defect-fix release for issue #23.

A listener no longer stops accepting forever once it has served `maxConcurrentConnections` sessions. The ceiling had been handed to Network.framework's `newConnectionLimit`, which counts connections over the listener's whole life rather than at one time, so a long-lived server died permanently once it had served that many total sessions — silently, while every other transport it served kept working, so each new WebTransport session simply timed out. The runtime now counts in-flight connections itself and returns each slot once; a connection over the ceiling is still refused before its handshake is driven.

## [1.3.6](https://github.com/Pummelchen/WebTransport/releases/tag/1.3.6) — 12 September 2026

A defect-fix release from an audit of the codecs, the runtime and the command-line tools. One new validation entry point (`QUICTransportParameters.validated()`); no wire-format change.

- A timed-out `acceptSession` used to leave its waiter at the head of the connection queue, so the next accepted connection was handed to the abandoned waiter and dropped. Under the documented accept loop with its one-second default, every client arriving slower than the timeout was lost. Shutdown now also wakes parked accepts.
- A PKCS#12 identity whose certificate carries explicit elliptic-curve parameters — what the macOS system `openssl` (LibreSSL 3.3.6) emits for an EC key — throws a catchable `WebTransportNetworkRuntimeError` instead of terminating the process.
- `.certificateChain` explains a rejected private key instead of failing with a bare `OSStatus -50`, naming the expected form and byte length.
- `connectSession` cancels its inbound handler task on every failure path.
- DATAGRAM and PING frames are no longer retransmittable.
- `NEW_CONNECTION_ID` rejects a zero-length connection ID; `HKDF-Expand` is capped at `255 * HashLen`; `--max-sessions` is bounded and `--listen` exits non-zero when it served nothing.
- Long-header fixed and reserved bits, zero-length Retry tokens, transport-parameter values, the `retire_prior_to` watermark, the CRYPTO reassembly ceiling, an explicit concurrency limit ignored with a policy, and silent datagram truncation are all fixed.

## [1.3.5](https://github.com/Pummelchen/WebTransport/releases/tag/1.3.5) — 16 August 2026

The release the full remote interoperability matrix stands behind: seven proofs across five independent implementations with platform system trust over a routable path. The tree is formatted and the formatter is a blocking gate.

## [1.3.4](https://github.com/Pummelchen/WebTransport/releases/tag/1.3.4) — 16 August 2026

Encodes the QPACK Required Insert Count as RFC 9204 specifies rather than raw, removing the one known wire-level disagreement with a conforming peer, and bounds the CRYPTO stream reassembly buffer. Because it changes the wire encoding, the containerized matrix was re-run: 5/5.

## [1.3.3](https://github.com/Pummelchen/WebTransport/releases/tag/1.3.3) — 16 August 2026

The session-establishment failures under load are attributed to Network.framework dropping an inbound QUIC stream — reproducible without any WebTransport code — and reported as `peerControlStreamNotDelivered` instead of a bare timeout. The acknowledgement tracker is bounded.

## [1.3.1](https://github.com/Pummelchen/WebTransport/releases/tag/1.3.1) — 15 August 2026

Refuses an inbound QUIC stream that the transport delivers twice. A correctness fix: a QUIC connection never reuses a stream identifier. It does not change session-establishment reliability under load.

## [1.3.0](https://github.com/Pummelchen/WebTransport/releases/tag/1.3.0) — 15 August 2026

Server TLS identity injection, graceful shutdown, connection admission limits and certificate expiry reporting. Fixes the HTTP/3 critical-stream violations that made browsers refuse the connection and the inbound-stream delivery defects that hung some sessions. **The development certificate is now refused on non-loopback binds** — the one change in this series that is not backwards compatible.

## [1.2.0](https://github.com/Pummelchen/WebTransport/releases/tag/1.2.0) — 11 August 2026

- Baseline raised to Xcode 26.6 and Swift 6.3.3.
- Strict memory-safety, complete concurrency and explicit `Sendable` diagnostics enabled.
- Apple framework boundaries modernized.

## [1.1.0](https://github.com/Pummelchen/WebTransport/releases/tag/1.1.0) — 11 August 2026

- Updated the implementation to `draft-ietf-webtrans-http3-16`.
- Added draft-16 flow control, optimistic capsules, close validation and TLS exporter binding.
- Hardened endpoint reporting, local trust handling and IPv6 loopback coverage.

## [1.0.0](https://github.com/Pummelchen/WebTransport/releases/tag/1.0.0) — 20 June 2026

- Published the repository-root SwiftPM package and the public Swift API.
- Delivered the layered HTTP/3, QUIC, TLS, runtime and command-line implementation.
- Added reproducible builds, conformance coverage and independent interoperability tooling.
