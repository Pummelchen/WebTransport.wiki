# Changelog

- **[1.3.7](https://github.com/Pummelchen/WebTransport/releases/tag/1.3.7) — 13 September 2026**
  A defect-fix release for issue #23.
  A listener no longer stops accepting forever once it has served `maxConcurrentConnections` sessions. The ceiling was passed to `NetworkListener.newConnectionLimit`, which counts connections over the listener's whole life rather than at one time: a listener built with a limit of 2 accepts two connections and never a third, however long ago the first two ended, and an ended connection does not return its slot. A long-lived server therefore died permanently after that many total sessions — the default of 16 is low enough to reach in normal operation — silently, while every other transport it served kept working, so each new WebTransport session simply timed out. The listener now runs without a framework limit and the runtime counts in-flight connections itself, returning each slot once when the session closes, when the peer closes it, when a session is released without being closed, or when an accept fails. Connections over the ceiling are still refused before their handshake is driven. Resolves issue #23; see `WT-84` in the [[Project Tracker|Project-Tracker]]. The package test count rose from 294 at 1.3.6 to 297: five sequential sessions against a ceiling of 2, the reported shape of the default ceiling of 16 with twenty sequential sessions, and a connection arriving while the ceiling is held by a live session, which must still be refused. Recorded there as `WT-85`: a started `NetworkConnection` cannot be cancelled, so a cleanly closed session leaves its QUIC connection to the framework until the peer closes it or it idles out.

- **[1.3.6](https://github.com/Pummelchen/WebTransport/releases/tag/1.3.6) — 12 September 2026**
  A defect-fix release from an adversarial audit of the codecs, the runtime and the command-line tools. No wire-format changes; the public API gains one validation entry point and one error case.
  A PKCS#12 bundle whose certificate carries explicit elliptic-curve parameters — what the macOS system `openssl` (LibreSSL 3.3.6) emits for an EC key — no longer terminates the process. `SecPKCS12Import` raises an Objective-C exception rather than returning a status for an identity it cannot build, and Swift cannot catch one, so the failure used to abort the host application. The import now runs behind an exception boundary in a new internal `WebTransportSecurityShim` target, so `listen(on:)` throws a `WebTransportNetworkRuntimeError` naming the cause. Resolves issue #20. Named-curve EC and RSA identities are unaffected.
  `.certificateChain` now explains a rejected private key instead of failing with a bare `OSStatus -50`: the parameter needs the representation `SecKeyCopyExternalRepresentation` returns, not the DER that `openssl` writes, and the error names the expected form and byte length. The required encoding is documented on the case and in [[Getting Started|Getting-Started]], which gained a server-identity section covering both constraints. Resolves issue #21.
  An identity whose private key cannot be read is refused with the reason attached, rather than deferring the failure to the first peer handshake. The PKCS#12 error no longer repeats Security.framework's raw exception reason, per the [[Security and Trust|Security-and-Trust]] rule on framework-supplied text, and the imported identity is read through a type check rather than a forced cast.
  The widest-reaching audit fix is the accept queue: a timed-out accept used to leave its waiter at the head of the queue, so the next accepted connection was handed to the abandoned waiter and dropped. Under the documented accept loop with its one-second default, every client arriving slower than the timeout was lost. Shutdown now also wakes parked accepts, which is what created those waiters.
  A timed-out accept no longer consumes the next connection. `acceptSession` bounds its queue wait with a timeout, and a cancelled continuation is never resumed, so the abandoned waiter stayed at the head of the queue and was handed the next accepted connection — then dropped it.
  `connectSession` cancels its inbound handler task on every failure path rather than only when the peer rejects the session.
  DATAGRAM and PING frames are no longer retransmittable (RFC 9221 section 5.2, RFC 9000 section 13.3), so a caller resending `retransmittableFrames` no longer re-sends unreliable datagrams.
  `NEW_CONNECTION_ID` rejects a zero-length connection ID (RFC 9000 section 19.15); `HKDF-Expand` is capped at `255 * HashLen` (RFC 5869 section 2.3) instead of wrapping its block counter; `--max-sessions` is bounded and `--listen` exits non-zero when it served nothing.
  Also fixed: long-header Fixed Bit and reserved bits, a zero-length Retry token, transport-parameter value validation, the `retire_prior_to` watermark, the CRYPTO reassembly ceiling, an explicit concurrency limit ignored with a policy, and silent datagram truncation.

- **[1.3.5](https://github.com/Pummelchen/WebTransport/releases/tag/1.3.5) — 16 August 2026**
  The widest-reaching fix is the accept queue: a timed-out accept used to leave its waiter at the head of the queue, so the next accepted connection was handed to the abandoned waiter and dropped. Under the documented accept loop with its one-second default, every client arriving slower than the timeout was lost. Shutdown now also wakes parked accepts, which is what created those waiters.
  A timed-out accept no longer consumes the next connection. `acceptSession` bounds its queue wait with a timeout, and a cancelled continuation is never resumed, so the abandoned waiter stayed at the head of the queue and was handed the next accepted connection — then dropped it. Reachable from the documented accept loop `while true { try await acceptSession() }`, whose one-second default planted an abandoned waiter on every idle timeout, losing every connection that arrived slower than that. Shutdown now also wakes a parked accept instead of leaving it to time out, which is how those waiters were created.
  `connectSession` cancels its inbound handler task on every failure path rather than only when the peer rejects the session.
  DATAGRAM and PING frames are no longer retransmittable (RFC 9221 section 5.2, RFC 9000 section 13.3), so a caller resending `retransmittableFrames` no longer re-sends unreliable datagrams.
  `NEW_CONNECTION_ID` rejects a zero-length connection ID (RFC 9000 section 19.15); `HKDF-Expand` is capped at `255 * HashLen` (RFC 5869 section 2.3) instead of wrapping its block counter; `--max-sessions` is bounded and `--listen` exits non-zero when it served nothing.

  Also: long-header Fixed Bit and reserved bits, a zero-length Retry token, transport-parameter value validation, the `retire_prior_to` watermark, and silent datagram truncation.

  No behaviour change. The remote interoperability matrix passes 7/7 across five independent implementations for the first time, with platform system trust over a routable path. The tree is formatted and the formatter is now a blocking CI gate.
- **[1.3.4](https://github.com/Pummelchen/WebTransport/releases/tag/1.3.4) — 16 August 2026**
  Encodes the QPACK Required Insert Count as RFC 9204 specifies rather than raw, removing the one known wire-level disagreement with a conforming peer, and bounds the CRYPTO stream reassembly buffer. Interop 5/5.
- **[1.3.3](https://github.com/Pummelchen/WebTransport/releases/tag/1.3.3) — 16 August 2026**
  Attributes the establishment failures under load to Network.framework dropping an inbound QUIC stream, reproducible without any WebTransport code, and reports them as `peerControlStreamNotDelivered` instead of a bare timeout. Bounds what the acknowledgement tracker remembers.
- **[1.3.1](https://github.com/Pummelchen/WebTransport/releases/tag/1.3.1) — 15 August 2026**
  Refuses an inbound QUIC stream that the transport delivers twice, which a connection never legitimately does. A correctness fix: it removes the `unknown WebTransport stream marker: 0` failure, but does not change session establishment reliability, which is load-sensitive in both releases.
- **[1.3.0](https://github.com/Pummelchen/WebTransport/releases/tag/1.3.0) — 15 August 2026**
  Server TLS identity injection, graceful shutdown, admission limits and certificate expiry reporting. Fixes the critical-stream violations that blocked browsers and the inbound-stream delivery defects that hung session establishment. The development certificate is now refused on non-loopback binds, which is not backwards compatible. Code audit by Claude Opus 5.

- **[1.2.0](https://github.com/Pummelchen/WebTransport/releases/tag/1.2.0) — 11 August 2026**
  - Raised the baseline to Xcode 26.6 and Swift 6.3.3.
  - Enabled strict memory-safety, complete concurrency, and explicit `Sendable` diagnostics.
  - Modernized Apple framework boundaries and refreshed the project documentation.

- **[1.1.0](https://github.com/Pummelchen/WebTransport/releases/tag/1.1.0) — 11 August 2026**
  - Updated the implementation to `draft-ietf-webtrans-http3-16`.
  - Added draft-16 flow control, optimistic capsules, close validation, and TLS exporter binding.
  - Hardened endpoint reporting, local trust handling, and IPv6 loopback coverage.

- **[1.0.0](https://github.com/Pummelchen/WebTransport/releases/tag/1.0.0) — 20 June 2026**
  - Published the repository-root SwiftPM package and public Swift API.
  - Delivered the layered HTTP/3, QUIC, TLS, runtime, and command-line implementation.
  - Added reproducible builds, conformance coverage, and independent interoperability tooling.
