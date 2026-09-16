# WebTransport

WebTransport is an actively developed Swift reference implementation of WebTransport over HTTP/3. It combines a high-level Swift concurrency API with layered protocol modules, command-line peers, conformance tests, and independent interoperability tooling.

## Current baseline

| | |
| --- | --- |
| Release | [1.4.0](https://github.com/Pummelchen/WebTransport/releases/tag/1.4.0) |
| Protocol | IETF `draft-ietf-webtrans-http3-16`, published 6 July 2026 |
| Platform | macOS 26 or later |
| Toolchain | Xcode 27 or later, Swift 6.4 or later, Swift language mode 6 |
| Runtime | Network.framework QUIC with Apple Security and CryptoKit |

The Swift compliance matrix passes in full. The `C99/` tree is a second implementation in progress: **Phases 0 to 11 are complete** -- Phase 10's test port is the tree's 97 CTest tests -- and **Phase 12's cross-platform CI is partly in place** on `main` -- the build system and core utilities, the QUIC wire core, the crypto provider and packet protection, a TLS 1.3 handshake that runs end to end over CRYPTO frames, the QUIC connection runtime, the HTTP/3 core, QPACK including its dynamic table, the draft-16 WebTransport session layer with its capsules and flow control, and the public consumer API (an opaque session handle, the event-loop seam, the session's flow control, endpoints and trust, a self-signed identity for local development, and a one-call client opening sequence). It RUNS sessions: the conformance tool stands up two endpoints in one process over IPv4 and IPv6 -- handshake, an extended CONNECT accepted by the draft-16 validator, a response, a message on a WebTransport stream and a message as a datagram -- and `wt-client-c99` and `wt-server-c99` exchange a session with each other in two processes. Four CTest entries are end-to-end rather than codec-level. It also **interoperates**: `C99/scripts/run-container-interop.sh` completes a whole session **and the message exchange** against every peer this repository can start -- `pywebtransport`/`aioquic`, `quinn` and `quiche` -- in a container (the peer logs `stream in: 13 bytes` / `stream echoed` and the client reports `received 13 byte(s)`), and `pywebtransport`'s own client completes one against `wt-server-c99`, so both directions are covered. The native Windows CI leg is enforced and a `linux-debian13` leg runs the suite in a `debian:trixie` container; what remains is tracked on the [[C99 tracker|Project-Tracker-C99]] -- no FreeBSD CI job (`WT-223`), and the plan's MSVC and Clang-CL Windows variants -- and both platforms are measured by hand (the whole suite on a real FreeBSD 15.1 kernel; **85 of 85 test executables under Wine, 64,900 checks**), the tree compiles, links and runs for Windows, and the VPS matrix is closed at **seven proofs across five independent implementations** with `--trust system`. Running the Windows branch is what found and fixed `WT-199` and `WT-200`. Its status is tracked at [[Implementation Status|Implementation-Status]] and [[Project Tracker|Project-Tracker]].

## Project intent

The repository is designed to make WebTransport behavior inspectable and testable in Swift:

- a small application-facing API for clients, listeners, sessions, streams, and datagrams;
- separate HTTP/3, QUIC, TLS, crypto, and network-runtime layers;
- explicit malformed-input, flow-control, trust, and lifecycle behavior;
- reproducible command-line releases and external interoperability evidence.

This is a reference implementation under active development. Review [[Known Limitations|Known-Limitations]] before production adoption.

## Start here

### Use the package

- [[Getting Started|Getting-Started]] — install the package, connect a client, run a server, and use the CLI tools.
- [[Implementation Status|Implementation-Status]] — understand the supported API and protocol coverage.
- [[Known Limitations|Known-Limitations]] — review platform, runtime, and evidence boundaries.

### Understand the implementation

- [[Architecture]] — package layers, connection flows, ownership, and trust boundaries.
- [[Repository Guide|Repository-Guide]] — find the source, tests, scripts, and owning modules.
- [DocC API reference](https://github.com/Pummelchen/WebTransport/tree/main/Swift/Sources/WebTransport/WebTransport.docc) — public Swift API documentation source.

### Develop and release

- [[Development and Testing|Development-and-Testing]] — build, test, and choose validation by change type.
- [[Security and Trust|Security-and-Trust]] — preserve trust, parsing, logging, and secret-handling invariants.
- [[Release and Interoperability|Release-and-Interoperability]] — CI, release artifacts, and third-party proofs.
- [[Project Tracker|Project-Tracker]] — what is being worked on, what has been fixed, and what is known but unscheduled.

## Quick verification

From the repository root:

```sh
swift build
swift test
swift run WebTransportClient --scenario all
swift run WebTransportServer --scenario all
```

Use the [security advisory form](https://github.com/Pummelchen/WebTransport/security/advisories/new) for private vulnerability reports.
