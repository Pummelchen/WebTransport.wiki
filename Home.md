# WebTransport

WebTransport is a native implementation of WebTransport over HTTP/3. The active implementation is a Swift package for macOS, with library APIs, command-line clients and servers, protocol conformance scenarios, and interoperability tooling.

The Swift implementation targets IETF `draft-ietf-webtrans-http3-16`, published on 6 July 2026. The project's compatibility score is measured against draft 16.

- [Protocol draft](https://datatracker.ietf.org/doc/draft-ietf-webtrans-http3/)
- [Source repository](https://github.com/Pummelchen/WebTransport)
- [Security reporting](https://github.com/Pummelchen/WebTransport/security/advisories/new)

## Documentation

- [[Getting Started|Getting-Started]]: requirements, package integration, and local client/server use.
- [[Implementation Status|Implementation-Status]]: implemented Swift capabilities and planned language ports.
- [[Architecture]]: runtime flows, package graph, and component responsibilities.
- [[Repository Guide|Repository-Guide]]: source layout and ownership boundaries.
- [[Development and Testing|Development-and-Testing]]: build, test, conformance, and contributor workflow.
- [[Security and Trust|Security-and-Trust]]: trust policy, sensitive data, and review-sensitive areas.
- [[Release and Interoperability|Release-and-Interoperability]]: CI, release artifacts, and third-party proof runners.
- [[Known Limitations|Known-Limitations]]: current platform, tooling, and implementation constraints.

## Implementation status

| Implementation | Draft-16 compatibility | Current state |
| --- | ---: | --- |
| Swift | 100% | Active SwiftPM package and CLI implementation. |
| C99 | 0% | Planned directory structure and implementation plan only. |
| C++ (`CPP`) | 0% | Planned directory structure and implementation plan only. |

The Swift implementation includes the public network-backed API, HTTP/3 and WebTransport protocol handling, QUIC/TLS support, stream and datagram operations, conformance scenarios, process and hardening tests, release packaging, and external interoperability runners.

## Quick verification

From the repository root:

```sh
swift build
swift test
swift run WebTransportClient --scenario all
swift run WebTransportServer --scenario all
```

See [[Development and Testing|Development-and-Testing]] for focused tests and environment-sensitive checks.
