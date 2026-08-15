# Changelog

- **[1.3.1](https://github.com/Pummelchen/WebTransport/releases/tag/1.3.1) — 15 August 2026**
  Fixes an inbound QUIC stream delivered twice by the transport being processed twice, the main remaining cause of sessions failing to establish. Paired runs against the 1.3.0 binaries: 14 / 2100 failures before, 1 / 1400 after.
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
