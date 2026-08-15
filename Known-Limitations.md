# Known Limitations

This page defines the current boundary of the reference implementation.

## Platform

- The active runtime requires macOS 26, Xcode 26.6 or later, Swift 6.3.3 or later, Network.framework, Apple Security, CryptoKit, and Darwin APIs.
- Published command-line artifacts are Apple Silicon Mach-O binaries.
- The project does not currently provide Linux, Windows, browser, or cross-platform Swift runtime support.

## API and runtime scope

- Real client and server sessions use packet transport. Frame transport exists only inside lower-level conformance scenarios.
- The high-level API exposes bidirectional streams; core unidirectional stream behavior is not yet surfaced through `WebTransportSession`.
- The server admission layer is protocol policy plus connection concurrency and rate limits. It is not application authentication or authorization.
- Local self-signed trust is development-only and restricted to loopback endpoints. The generated server certificate is likewise refused on non-loopback binds.
- A listener's TLS identity is fixed when the listener is created. Network.framework builds listener parameters once per listener rather than once per connection, so a renewed certificate cannot be swapped in on a live listener; rotation replaces the listener and leaves the port briefly unbound.
- Serving browsers requires `settingsValidation: .interoperable`. The default is `.draft16Strict`, which rejects peers implementing earlier revisions — browsers among them.

## Session establishment reliability

About 0.07% of loopback sessions — 1 in 1400 measured — still fail to establish
and end in a timeout rather than an error.

The causes found so far are fixed on `main` and are not in 1.3.0. Inbound streams
arriving before a handler was attached were discarded, and an inbound stream that
Network.framework delivered twice was processed twice. Together those took the
measured rate from roughly 5% to 0.07%, and the
`unknown WebTransport stream marker: 0` failure has not been seen since. See
[[Audit Phase 05|Audit-Phase-05]] for the measurements.

One residual case remains and has not been reproduced under instrumentation,
because enabling the debug log suppresses it. Applications that must establish a
session reliably should still treat a connect timeout as retryable.

## Repository scope

- `C99/` and `CPP/` are plans and skeletons, not working implementations.
- The root and nested Swift package manifests have intentionally different product sets and must be kept synchronized for shared modules. `Swift/check-manifest-sync.sh` enforces this in CI.
- Formatting is described by `.swift-format` and linted in CI as an advisory step. Making it blocking requires reformatting the tree once, deliberately.

## Evidence boundaries

- Release 1.3.0 was published on 15 August 2026. Release 1.2.0 passed the local four-proof interoperability gate on 11 August 2026.
- The remote matrix was rerun on 14 August 2026 against current code and passed 4 of 7 proofs across 3 of 5 implementations: pywebtransport/aioquic (stream), web-transport-quinn (stream and datagram), and web-transport-quiche (stream). Those four are the same proofs the 1.2.0 release gate required, and unlike the containerized matrix they ran with platform system trust against a CA-issued certificate over a routable path.
- The remaining three proofs are unproven on current code: hyperium/h3-webtransport (datagram) and erlang-webtransport (stream and datagram) are not currently deployed. Their last evidence is 20 June 2026, predating the CONNECT path changes.
- The containerized matrix and browser verification cover protocol interop only: loopback, self-signed certificates.
- Approximately 21,000 of the Swift source lines have been reviewed by pattern analysis rather than read line by line. Passing tests establish that the code does what its authors intended, not that their intent matches the specification.
- Generated proofs and release artifacts under `.build/` are local evidence and are not source-controlled.

## Changes requiring deliberate review

- trust policy, certificate handling, TLS/QUIC key state, or public log redaction;
- parser, buffering, flow-control, and resource limits;
- supported platform or Swift/macOS baseline;
- release reproducibility or interoperability gates;
- claims that planned language ports are implemented.
