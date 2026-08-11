# Known Limitations

This page defines the current boundary of the reference implementation.

## Platform

- The active runtime requires macOS 26, Xcode 26.6 or later, Swift 6.3.3 or later, Network.framework, Apple Security, CryptoKit, and Darwin APIs.
- Published command-line artifacts are Apple Silicon Mach-O binaries.
- The project does not currently provide Linux, Windows, browser, or cross-platform Swift runtime support.

## API and runtime scope

- Real client and server sessions use packet transport. Frame transport exists only inside lower-level conformance scenarios.
- The high-level API exposes bidirectional streams; core unidirectional stream behavior is not yet surfaced through `WebTransportSession`.
- The server admission layer is protocol policy, not application authentication or authorization.
- Local self-signed trust is development-only and restricted to loopback endpoints.

## Repository scope

- `C99/` and `CPP/` are plans and skeletons, not working implementations.
- The root and nested Swift package manifests have intentionally different product sets and must be kept synchronized for shared modules.
- No dedicated lint or formatting command is configured.

## Evidence boundaries

- Release 1.1.0 passed the local four-proof interoperability gate on 11 August 2026.
- The broader five-implementation VPS matrix is retained evidence from 20 June 2026 and should be rerun before a new current-compatibility claim.
- Generated proofs and release artifacts under `.build/` are local evidence and are not source-controlled.

## Changes requiring deliberate review

- trust policy, certificate handling, TLS/QUIC key state, or public log redaction;
- parser, buffering, flow-control, and resource limits;
- supported platform or Swift/macOS baseline;
- release reproducibility or interoperability gates;
- claims that planned language ports are implemented.
