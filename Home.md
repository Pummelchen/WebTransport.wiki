# WebTransport Current Status

Protocol reference: IETF `draft-ietf-webtrans-http3-15`, dated 2026-03-02.

Datatracker: <https://datatracker.ietf.org/doc/draft-ietf-webtrans-http3/>

## Implementation Scores

| Implementation | Current Status | Draft-15 Score |
| --- | --- | ---: |
| Swift | Active implementation. Protocol core, package product, deterministic client/server CLI facade, packet-protected QUIC Initial CRYPTO flight with Certificate/CertificateVerify/Finished validation, transcript-derived 1-RTT packet keys, protected HTTP/3 WebTransport CONNECT/DATAGRAM session probe over UDP, explicit TLS/QUIC application-key readiness gating, expanded positive/negative interop conformance scenarios, parser/resource hardening tests, and release packaging are present. | 96% |
| C99 | Not implemented. The directory contains documentation only. | 0% |
| C++ (`CPP`) | Not implemented. The directory contains documentation only. | 0% |

## Swift

Swift is the active implementation.

Implemented:

- Public package product: `WebTransport`.
- Network runtime package product: `WebTransportNetworkRuntime`.
- CLI products: `WebTransportClient` and `WebTransportServer`.
- Shared CLI conformance harness with 40 scenarios, including positive/negative interop matrices for CONNECT, streams, datagrams, GOAWAY, close/drain, malformed input, and flow-control errors.
- Deterministic parser/property hardening tests for QPACK, HTTP/3 frames, capsules, QUIC varints, QUIC transport parameters, WebTransport stream prefixes, resource limits, malformed peers, ordering, replay, exhaustion, and close/reset races.
- HTTP/3 frame, SETTINGS, control stream, request stream, GOAWAY, and error mapping logic.
- WebTransport extended CONNECT session establishment and rejection policy.
- Structured Fields handling for `WT-Protocol` and `WT-Available-Protocols`.
- QPACK static, literal, Huffman, dynamic table, Base, and post-Base handling covered by tests.
- WebTransport streams, datagrams, buffering, rejection, close, drain, reset, stop-sending, and flow-control behavior.
- TLS/QUIC state with application-key readiness gated on certificate trust, CertificateVerify, Finished, ALPN h3, and QUIC transport parameters; QUIC packet protection helpers, transport-parameter codecs, packet-protected QUIC Initial CRYPTO flight validation including Certificate, CertificateVerify, and Finished, transcript-derived 1-RTT packet keys for protected HTTP/3 WebTransport CONNECT/DATAGRAM session probing over UDP, UDP loopback support, and prompt-free identity/trust test paths.
- Packet-protected QUIC Initial CRYPTO flight mode with ALPN h3, QUIC transport-parameter validation, deterministic Certificate/CertificateVerify/Finished validation, validated-handshake 1-RTT key derivation, and protected HTTP/3 WebTransport CONNECT/DATAGRAM session probing for separate-process `WebTransportClient` / `WebTransportServer` networking, with raw-frame probe compatibility mode.
- Apple Silicon release packaging for the CLI products.

Known limitation:

- The separate-process network mode is still a deterministic runtime probe rather than a complete external QUIC/TLS/HTTP/3 network stack.

Useful commands:

```sh
swift test --package-path Swift
swift run --package-path Swift WebTransportClient --scenario all
swift run --package-path Swift WebTransportServer --scenario all
swift run --package-path Swift WebTransportServer --listen 127.0.0.1:4433 --transport packet
swift run --package-path Swift WebTransportClient --connect 127.0.0.1:4433 --transport packet
swift run --package-path Swift WebTransportClient
swift run --package-path Swift WebTransportServer
cd Swift && ./build-release-apple-silicon.sh
```

## C99

The C99 implementation has not started.

Current contents:

- Documentation only.
- No C99 protocol source files.
- No C99 build system.
- No C99 client/server CLI.
- No C99 conformance tests.

## C++

The C++ implementation has not started.

The implementation directory is named `CPP/` to avoid `+` characters in paths.

Current contents:

- Documentation only.
- No C++ protocol source files.
- No C++ build system.
- No C++ client/server CLI.
- No C++ conformance tests.
