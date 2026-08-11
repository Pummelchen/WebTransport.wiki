# Architecture

The Swift implementation is split into application, runtime, protocol, and platform layers so WebTransport behavior can be tested independently from Network.framework integration.

## Layered design

| Layer | Modules | Responsibility |
| --- | --- | --- |
| Application | `WebTransport`, `WebTransportClient`, `WebTransportServer` | Public Swift concurrency API and command-line entry points. |
| Runtime | `WebTransportNetworkRuntime` | Network.framework QUIC connections, listeners, sessions, trust, endpoints, and lifecycle. |
| HTTP/3 | `WebTransportHTTP3Core` | HTTP/3, QPACK, extended CONNECT, sessions, streams, datagrams, capsules, and WebTransport flow control. |
| QUIC and TLS | `WebTransportQUICCore`, `WebTransportTLSCore` | QUIC codecs/state and TLS 1.3 handshake/key state. |
| Apple platform | `WebTransportCryptoApple`, `WebTransportUDPApple` | CryptoKit/Security-backed packet helpers and loopback UDP support. |
| Conformance | `WebTransportCLIConformance` | Shared positive and negative scenarios used by both CLI products. |

The root package is the public integration surface. The nested package adds smoke executables and shared test support while reusing the same implementation sources.

## Client connection flow

1. `WebTransportClient` validates the public configuration and packet transport.
2. `WebTransportQUICClient` applies the selected trust policy and opens a Network.framework QUIC connection.
3. Client and peer exchange HTTP/3 control streams and settings.
4. The client sends an extended CONNECT request and any configured optimistic capsules.
5. Response headers, settings, subprotocol selection, and session policy are validated.
6. `WebTransportNetworkSession` exposes application streams, datagrams, drain, close, and exporter material through `WebTransportSession`.

## Server connection flow

1. `WebTransportServer` creates a configured Network.framework listener.
2. The runtime accepts a QUIC connection and exchanges HTTP/3 control streams.
3. The server decodes the extended CONNECT request while retaining optimistic capsule bytes.
4. `WebTransportServerSessionPolicy` evaluates authority, path, optional origin, subprotocols, and required settings.
5. Accepted requests receive a successful response before optimistic capsules are processed; rejected-request capsule bytes are discarded.
6. The listener returns a `WebTransportSession` or serves a single echo-style exchange for CLI compatibility.

## State and ownership

- `WebTransportListeningServer` owns listener acceptance, its bound endpoint, certificate fingerprint, and shutdown.
- `WebTransportSession` owns the application view of one accepted CONNECT session.
- Runtime actors and queues serialize mutable session and stream state.
- `WebTransportBidirectionalStream` wraps one runtime QUIC stream; prefix parsing and mutable transport state remain runtime-owned.
- Protocol-core types are value-oriented where practical so parsers and state transitions can be tested deterministically.

## Protocol boundaries

`WebTransportHTTP3Core` validates peer-controlled HTTP/3, QPACK, capsule, session, stream, and datagram input. It owns draft-specific settings, error mapping, flow-control invariants, buffering limits, and CONNECT lifecycle rules.

`WebTransportQUICCore` provides wire formats and state primitives used by both the deterministic test path and the production runtime. `WebTransportTLSCore` models TLS/QUIC handshake readiness and exporter state; Network.framework supplies the production network transport.

## Trust boundaries

- Command-line, configuration, environment, and network input are untrusted.
- Platform certificate trust is the client default.
- Local self-signed trust is explicit and loopback-only.
- Public logs and errors exclude secrets, packet or datagram payloads, connection identifiers, raw session identifiers, and peer close text.
- Interoperability tools write generated proof material under `.build/`; credentials and private endpoint material must never be committed.

See [[Security and Trust|Security-and-Trust]] for required invariants and [[Repository Guide|Repository-Guide]] for source ownership.
