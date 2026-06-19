# WebTransport Wiki

WebTransport is a native implementation project for the HTTP/3 WebTransport
protocol. The repository will contain three independent implementations:

- Swift
- C99
- C++ in the `CPP` directory

Each implementation will provide a reusable library plus client and server test
environments.

## Project Bible

The authoritative protocol reference for this project is the latest IETF
`draft-ietf-webtrans-http3` document:

<https://datatracker.ietf.org/doc/draft-ietf-webtrans-http3/>

As of 2026-06-19, the current datatracker draft is
`draft-ietf-webtrans-http3-15`. Until the document is published as a final RFC,
all implementation decisions must follow the latest revision available from the
canonical datatracker page.

Authority rules:

- The latest IETF draft wins over older draft revisions.
- The final RFC wins once it replaces the draft.
- Browser behavior, sample code, blog posts, and local notes are secondary evidence.
- Any temporary divergence from the draft must be explicitly documented in the
  affected implementation directory.

## Swift macOS 26 Plan

The Swift implementation targets macOS 26 server and client apps using only Apple
and Xcode-provided libraries. The first milestone audited Network.framework QUIC
capabilities:

- QUIC listener and client connection setup.
- HTTP/3 ALPN negotiation.
- Bidirectional and unidirectional streams.
- QUIC datagrams.
- Server-side stream acceptance.
- Close, reset, and application error propagation.

The audit found Network.framework QUIC datagrams blocked for WebTransport use, so
the Swift production path is now a native QUIC/TLS/HTTP3/WebTransport stack over
Apple UDP and Apple crypto primitives. What Apple does not expose directly is
implemented in this repository with auditable Swift source, still with no
third-party libraries. The full plan is in the [Swift macOS 26 Plan](Swift-macOS26-Plan)
wiki page.

## Core Constraint

No external libraries will be used. Protocol code, test harnesses, and integration
layers should stay self-contained inside this repository.

## Repository Layout

```text
Swift/   Native Swift implementation, library, client tests, server tests
C99/     Native C99 implementation, library, client tests, server tests
CPP/     Native C++ implementation, library, client tests, server tests
```

The C++ implementation uses `CPP` as its directory name to avoid path and tooling
issues caused by `+` characters.

## Planned Protocol Areas

- QUIC transport primitives required by HTTP/3 WebTransport.
- TLS handshake integration required by QUIC.
- HTTP/3 frame parsing and serialization.
- WebTransport session setup over HTTP/3.
- Bidirectional and unidirectional stream handling.
- Datagram support where required by the protocol.
- Client/server interoperability tests.
- Shared test vectors across Swift, C99, and C++ where practical.

## Initial Roadmap

1. Define shared protocol milestones and test vectors.
2. Establish per-language build systems.
3. Implement low-level byte buffers, varint handling, and frame codecs.
4. Add QUIC packet parsing and serialization.
5. Add HTTP/3 stream handling.
6. Add WebTransport session negotiation.
7. Build client and server test environments for each language.

## Development Rules

- Keep each language implementation independent.
- Keep observable protocol behavior aligned across all three implementations.
- Isolate platform-specific networking and cryptographic primitives behind small
  internal interfaces.
- Favor readable, auditable protocol code over opaque abstraction.
- Update this wiki when the IETF draft, architecture, milestones, or test strategy
  changes.
