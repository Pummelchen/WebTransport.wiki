# Changelog

- **Unreleased**
  A PKCS#12 bundle whose certificate carries explicit elliptic-curve parameters — what the macOS system `openssl` (LibreSSL 3.3.6) emits for an EC key — no longer terminates the process. `SecPKCS12Import` raises an Objective-C exception rather than returning a status for an identity it cannot build, and Swift cannot catch one, so the failure used to abort the host application. The import now runs behind an exception boundary in a new internal `WebTransportSecurityShim` target, so `listen(on:)` throws a `WebTransportNetworkRuntimeError` naming the cause. Resolves issue #20. Named-curve EC and RSA identities are unaffected.
  `.certificateChain` now explains a rejected private key instead of failing with a bare `OSStatus -50`: the parameter needs the representation `SecKeyCopyExternalRepresentation` returns, not the DER that `openssl` writes, and the error names the expected form and byte length. The required encoding is documented on the case and in [[Getting Started|Getting-Started]], which gained a server-identity section covering both constraints. Resolves issue #21.
  An identity whose private key cannot be read is refused with the reason attached, rather than deferring the failure to the first peer handshake. The PKCS#12 error no longer repeats Security.framework's raw exception reason, per the [[Security and Trust|Security-and-Trust]] rule on framework-supplied text, and the imported identity is read through a type check rather than a forced cast.
- **[1.3.5](https://github.com/Pummelchen/WebTransport/releases/tag/1.3.5) — 16 August 2026**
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
