# Swift macOS 26 WebTransport Plan

This plan describes how to build the Swift WebTransport library for macOS 26
server and client apps using only Apple and Xcode-provided libraries. No
third-party libraries are allowed.

The project bible remains the latest IETF `draft-ietf-webtrans-http3` document
until a final RFC replaces it:

<https://datatracker.ietf.org/doc/draft-ietf-webtrans-http3/>

## Non-Negotiable Constraints

- Use Swift and Apple SDK frameworks only.
- Use the latest Apple-provided Swift toolchain for the targeted Xcode release.
  The package currently declares Swift tools 6.3 and Swift 6 language mode because
  Xcode 26.5 provides Apple Swift 6.3.2.
- Use no third-party package, vendored source, generated protocol stack, or external
  TLS, QUIC, HTTP/3, QPACK, or WebTransport implementation.
- Build with Xcode and Swift Package Manager.
- Support both server and client use from macOS apps.
- Support Apple Silicon only. The Swift implementation targets arm64 Macs,
  covering M1 through M5 class chips. Intel/x86_64 Mac builds are unsupported and
  must fail at compile time.
- Release builds must use SwiftPM release mode for Apple Silicon deployment. The
  checked-in `Swift/build-release-apple-silicon.sh` script builds with
  `swift build -c release --arch arm64` and verifies that the resulting binary is
  arm64-only.
- Keep the protocol implementation auditable and traceable to the current IETF draft.
- Never trigger macOS security authentication prompts from library code.

## No Security Prompts

The WebTransport library must run silently in host apps. It must not create,
unlock, import into, search, or mutate keychains. It must not perform private-key
operations that can cause macOS authentication UI to appear.

Server TLS identity handling must follow these rules:

- The library accepts explicit TLS identity material or an already-authorized
  Apple identity object from the host app.
- The library does not discover identities by keychain label, common name, or
  search list.
- The library does not generate development certificates.
- The library does not modify keychain ACLs or the user keychain search list.
- Any certificate enrollment, keychain access, private-key authorization, or user
  consent flow belongs to the host app, installer, or deployment tooling, not this
  library.
- If an Apple API would require authentication UI, the library must fail with a
  typed error instead of allowing a prompt.

Client trust handling must also be silent:

- Default client behavior uses system trust without custom UI.
- Optional custom trust evaluators must be explicit, non-interactive callbacks.
- The library must never display certificate prompts or attempt to add trust
  exceptions.

## Allowed Apple Components

- Swift standard library for core language and collections.
- Foundation for `Data`, dates, URLs, and basic utilities.
- Network framework for OS networking services such as UDP sockets, endpoints,
  path monitoring, listeners where appropriate, and scheduling integration.
- Network.framework QUIC may be used for capability audits and comparison spikes,
  but it is not the implementation boundary for WebTransport.
- Security framework for certificate, identity, and trust parsing/evaluation where
  this can be done without keychain prompts.
- CryptoKit and Apple crypto primitives for cryptographic helpers where the public
  Apple APIs provide the required algorithms.
- Dispatch, OSLog, and XCTest for scheduling, diagnostics, and tests.

## Explicitly Avoided Components

- `URLSession` as the WebTransport transport implementation. It can use HTTP/3 for
  normal URL loading, but it does not provide the low-level server and WebTransport
  control needed here.
- Third-party QUIC stacks.
- Third-party HTTP/3 stacks.
- Third-party QPACK implementations.
- Third-party TLS libraries.

## Transport Strategy Decision

This is a full native WebTransport implementation, not a wrapper around Apple's
high-level QUIC API.

Use Apple APIs for OS and cryptographic services. If Apple does not expose a
required WebTransport, HTTP/3, QPACK, QUIC, or TLS-for-QUIC primitive, implement
that primitive in this repository with auditable Swift source. The no-third-party
rule remains absolute.

The first Apple QUIC adapter spike tested whether Network.framework QUIC could
carry the complete WebTransport substrate:

1. Start a QUIC `NWListener` on localhost with a test certificate.
2. Connect with a QUIC `NWConnection` client.
3. Negotiate HTTP/3 ALPN.
4. Open client-initiated bidirectional streams.
5. Open client-initiated unidirectional streams.
6. Accept peer-initiated streams on the server.
7. Send and receive QUIC datagrams.
8. Surface close, reset, and application error codes.
9. Confirm that the APIs expose enough stream control to carry HTTP/3 stream types
   and WebTransport stream prefixes exactly as the draft requires.

Result: Network.framework QUIC proves listener/client startup, ALPN, and streams,
but it does not currently prove working datagrams on the same connection. That
blocks the Network.framework QUIC adapter path only. The project proceeds by
building a native Swift QUIC core that uses Apple-provided UDP and crypto services.

## Architecture

Use a layered design where only the lowest layer talks directly to Apple networking
APIs:

```text
App
  WebTransport public API
  WebTransport session, stream, datagram, and close semantics
  HTTP/3 request, control stream, frame, SETTINGS, and capsule handling
  QPACK encoder and decoder
  Native Swift QUIC streams, datagrams, flow control, loss recovery, and packet logic
  Native Swift TLS-for-QUIC integration over Apple crypto primitives
  Apple UDP/socket, scheduling, certificate, trust, and crypto services
```

The public WebTransport API must not expose `NWConnection` or any internal QUIC
object directly. Keep OS networking isolated behind an internal adapter so protocol
tests can run against in-memory transports and deterministic packet traces.

## Swift Package Layout

```text
Swift/
  Package.swift
  Sources/
    WebTransport/
      Public/
      Session/
      Streams/
      Datagram/
    WebTransportHTTP3/
      Frames/
      Settings/
      Capsules/
      QPACK/
    WebTransportQUICCore/
      Packets/
      Frames/
      Recovery/
      FlowControl/
      TLS/
      Datagram/
    WebTransportCryptoApple/
    WebTransportUDPApple/
    WebTransportQUICAppleAudit/
      Client/
      Server/
      TLS/
      NetworkAdapter/
    WebTransportTestSupport/
      InMemoryTransport/
      TestVectors/
  Tests/
    WebTransportTests/
    WebTransportHTTP3Tests/
    WebTransportQUICCoreTests/
    WebTransportQUICAppleAuditTests/
  Examples/
    ClientCLI/
    ServerCLI/
  Spikes/
    AppleQUICAudit/
    NativeQUICCore/
```

Initial targets:

- `WebTransport`: public client/server API and shared session logic.
- `WebTransportHTTP3`: HTTP/3, QPACK, capsule, frame, and settings codecs.
- `WebTransportQUICCore`: native QUIC packet, frame, stream, datagram, transport
  parameter, flow-control, close/reset, and recovery logic.
- `WebTransportCryptoApple`: Apple-backed cryptographic primitives needed by QUIC
  and TLS-for-QUIC.
- `WebTransportUDPApple`: Apple-backed UDP transport and timers.
- `WebTransportQUICAppleAudit`: retained Network.framework QUIC audit/probe code
  for comparison and Apple API regression checks, not the production transport.
- `WebTransportTestSupport`: in-memory test drivers and shared draft test vectors.
- `ClientCLI` and `ServerCLI`: local manual test environments.

Current checked-in SwiftPM targets:

- ✅ `WebTransportQUICCore`: QUIC byte, varint, packet, frame, transport
  parameter, packet-number codecs, `RESET_STREAM_AT`, reset-stream-at transport
  parameter, connection ID lifecycle, version policy, packet number spaces,
  ACK/loss/retransmission state, baseline congestion accounting, stream state
  machines, flow control, datagram bounds, and close/idle state.
- ✅ `WebTransportUDPApple`: prompt-free Apple UDP loopback transport.
- ✅ `WebTransportCryptoApple`: QUIC Initial, Handshake-style, and 1-RTT-style
  packet protection primitives using Apple crypto APIs.
- ✅ `WebTransportTLSCore`: TLS 1.3 for QUIC primitives, CRYPTO flight driver,
  TLS/QUIC connection state, prompt-free identity/trust inputs, and
  CertificateVerify verification.
- ✅ `WebTransportHTTP3Core`: HTTP/3 byte codecs, SETTINGS, stream type parsing,
  WebTransport draft constants including the `webtransport-h3` upgrade token and
  WebTransport-required SETTINGS, minimal QPACK for WebTransport HEADERS, and the
  Phase 6 HTTP/3 base connection layer plus Phase 7 WebTransport session
  establishment, with deterministic ALPN/settings/session-policy rejection paths.
- ✅ `AppleQUICSpike`: Network.framework QUIC capability audit executable.
- ✅ `NativeQUICCoreSpike`: native Swift QUIC/TLS/HTTP3/QPACK runtime proof
  executable, including TLS/QUIC handshake, key update, WebTransport close, and
  final-size close paths.

## Public API Shape

Keep the first API small and explicit:

```swift
public struct WebTransportClientConfiguration {
    public var serverName: String
    public var port: UInt16
    public var path: String
    public var origin: String?
}

public struct WebTransportServerConfiguration {
    public var listenHost: String
    public var port: UInt16
    public var certificateIdentity: SecIdentity
}

public protocol WebTransportSession: Sendable {
    func openBidirectionalStream() async throws -> WebTransportBidirectionalStream
    func openUnidirectionalStream() async throws -> WebTransportSendStream
    func receiveBidirectionalStreams() -> AsyncThrowingStream<WebTransportBidirectionalStream, Error>
    func receiveUnidirectionalStreams() -> AsyncThrowingStream<WebTransportReceiveStream, Error>
    func sendDatagram(_ data: Data) async throws
    func receiveDatagrams() -> AsyncThrowingStream<Data, Error>
    func close(code: UInt32, reason: String?) async
}
```

The actual API can evolve, but the first version should expose:

- Client connection and session establishment.
- Server listener and incoming session acceptance.
- Bidirectional streams.
- Unidirectional send and receive streams.
- Datagrams.
- Graceful close and error reporting.
- Backpressure through Swift concurrency rather than unbounded buffering.

## Implementation Phases

Status legend:

- ✅ Completed
- 🟡 In progress or partially proven
- ⬜ Not started
- ⛔ Blocked

### Phase 1: Transport Foundation — Status: ✅ Completed

Phase 1 establishes the real Swift transport path. The Network.framework QUIC
adapter audit is complete enough to show that Apple does not currently expose the
full WebTransport substrate through that API. The project therefore proceeds with a
native Swift QUIC core using Apple UDP/socket and crypto services.

#### Phase 1A: Apple QUIC Adapter Audit — Status: ✅ Completed With Adapter Blocked

Deliver a minimal localhost client and server using Network.framework QUIC. Prove
what Apple exposes directly, then decide whether this can be the production
transport adapter.

- ✅ Create `Swift/Package.swift` as a SwiftPM package.
- ✅ Require the latest Apple Swift mode currently used by the project: Swift tools
  6.3 and Swift 6 language mode.
- ✅ Enforce Apple Silicon-only Swift builds with an arm64 compile-time gate.
- ✅ Add `Swift/build-release-apple-silicon.sh` for optimized arm64 release builds.
- ✅ Create `AppleQUICSpike` as a macOS 26 executable using only Apple SDK
  frameworks.
- ✅ Verify compile-time access to `Network.QUIC`.
- ✅ Verify compile-time access to `NetworkListener<QUIC>`.
- ✅ Verify compile-time access to `NetworkConnection<QUIC>`.
- ✅ Verify compile-time access to bidirectional stream opening.
- ✅ Verify compile-time access to unidirectional stream opening.
- ✅ Verify compile-time access to inbound stream handling.
- ✅ Verify compile-time access to QUIC datagrams.
- ✅ Remove prompt-prone keychain/private-key loopback code.
- ✅ Confirm the committed spike does not import LocalAuthentication or keychain
  APIs. It imports Security only for explicit in-memory certificate and identity
  construction.
- ✅ Redesign runtime loopback testing around explicit, non-interactive TLS identity
  material supplied by a test harness.
- ✅ Prove prompt-free QUIC listener startup at runtime.
- ✅ Prove prompt-free QUIC client connection startup at runtime.
- ✅ Prove HTTP/3 ALPN negotiation at runtime.
- ✅ Prove client-initiated bidirectional streams at runtime.
- ✅ Prove client-initiated unidirectional streams at runtime.
- ✅ Prove server acceptance of peer-initiated streams at runtime.
- ✅ Audit QUIC datagram send and receive at runtime. Current macOS 26
  Network.framework result: both peers negotiate `usableDatagramFrameSize == 0`
  despite both sides configuring QUIC datagrams. The spike treats this as a
  completed adapter audit finding and exits cleanly without calling the unsafe
  datagram channel.
- ✅ Audit close, reset, and application error-code behavior at runtime. Stream FIN
  is exercised and the relevant Network.framework properties are exposed. Runtime
  application-error mutation is not safe enough to claim for the adapter, so the
  production path remains the native Swift QUIC core.
- ✅ Confirm that exposed stream controls can carry HTTP/3 stream types and
  WebTransport stream prefixes exactly as the draft requires.

Runtime command used for the latest Phase 1 evidence:

```sh
cd Swift
swift build
swift run AppleQUICSpike --loopback
```

Latest observed result:

```text
listener: ready on 127.0.0.1:<ephemeral-port>
client: state ready
streams: client bidirectional stream opened and echoed
server: accepted QUIC connection
alpn: h3 negotiated
streams: client unidirectional stream opened and accepted
reset: stream FIN path exercised; stream application error code setter is exposed
draft: stream controls can carry HTTP/3 stream type 0x54 and WebTransport session prefix
datagrams: usable sizes client=0 server=0
datagrams: Network.framework negotiated usable size 0; native QUIC path is required
phase1a: Network.framework QUIC adapter audit complete; adapter remains blocked for WebTransport datagrams
phase1a: audit finished without security prompts
```

Decision: the Network.framework QUIC adapter path is blocked for WebTransport
datagrams. This does not block the project. Missing protocol machinery will be
implemented natively in this repository.

#### Phase 1B: Native Swift QUIC Core Spike — Status: ✅ Completed

Deliver a localhost client/server proof that uses our own QUIC packet, stream, and
datagram implementation over Apple-provided UDP and crypto services.

- ✅ Create `WebTransportQUICCore` target.
- ✅ Create `WebTransportUDPApple` target for prompt-free localhost UDP I/O.
- ✅ Create `WebTransportCryptoApple` target for Apple-backed crypto primitives.
- ✅ Create `NativeQUICCoreSpike` executable.
- ✅ Implement QUIC variable-length integer encode/decode.
- ✅ Implement byte cursor and bounded buffer helpers.
- ✅ Implement QUIC long-header and short-header packet models.
- ✅ Implement QUIC packet number encode/decode helpers.
- ✅ Implement QUIC frame parser/serializer for `PADDING`, `PING`, `ACK`,
  `CRYPTO`, `STREAM`, `RESET_STREAM`, `STOP_SENDING`, `MAX_DATA`,
  `MAX_STREAM_DATA`, `MAX_STREAMS`, `DATA_BLOCKED`, `STREAM_DATA_BLOCKED`,
  `STREAMS_BLOCKED`, `NEW_CONNECTION_ID`, `RETIRE_CONNECTION_ID`,
  `CONNECTION_CLOSE`, `HANDSHAKE_DONE`, `DATAGRAM`, and `RESET_STREAM_AT`.
- ✅ Implement transport parameter encode/decode, including max datagram frame size.
- ✅ Implement the draft reset-stream-at transport parameter codepoint.
- ✅ Implement Initial packet protection key derivation.
- ✅ Implement Handshake and 1-RTT packet protection design using Apple crypto
  primitives where available.
- ✅ Implement deterministic packet trace tests for QUIC frame and packet round
  trips.
- ✅ Implement localhost UDP loopback packet exchange without security prompts.
- ✅ Prove client-to-server and server-to-client DATAGRAM frame encode/decode over
  the native connection.
- ✅ Prove client-initiated bidirectional stream frame exchange over the native
  connection.
- ✅ Prove client-initiated unidirectional stream frame exchange over the native
  connection.
- ✅ Prove reset, stop-sending, connection close, and application error-code frame
  behavior over the native connection.
- ✅ Confirm the native stream controls can carry HTTP/3 stream types and
  WebTransport stream prefixes exactly as the draft requires.
- ✅ Confirm the native implementation does not call keychain, LocalAuthentication,
  authorization, or certificate import APIs.

Runtime command used for the latest Phase 1B evidence:

```sh
cd Swift
swift test
swift run NativeQUICCoreSpike
```

Latest observed result:

```text
udp: client-to-server frame packet received from 127.0.0.1:<ephemeral-port>
frames: stream, datagram, reset, reset-stream-at, stop-sending, and close decoded
udp: server-to-client frame packet received
protection: Handshake/1-RTT style AEAD seal/open and header mask passed
tls: CRYPTO flights, X25519, ALPN h3, QUIC transport parameters, Finished verify data, and QUIC handshake/1-RTT keys passed
http3: frame headers, SETTINGS, stream types, draft-15 constants, and QPACK HEADERS passed
http3-layer: control streams, SETTINGS, request HEADERS, DATA policy, GOAWAY, and error mapping passed
webtransport-session: extended CONNECT, pseudo-headers, accept/reject, session IDs, settings, version, and mapping passed
phase1b: native QUIC core frame exchange over Apple UDP passed without security prompts
```

Phase 1 closure note: Phase 1 proves the native Swift transport foundation,
frame/packet codecs, Apple UDP loopback exchange, QUIC Initial key derivation,
Handshake/1-RTT style packet protection mechanics, and prompt-free behavior. The
Network.framework adapter audit remains useful as a capability probe but is not
the production transport path.

### Phase 2: Native QUIC Core Completion — Status: ✅ Completed

Turn the Phase 1B spike into the reusable Swift QUIC core required by HTTP/3 and
WebTransport.

- ✅ Connection ID lifecycle and retirement.
- ✅ Version negotiation policy for the supported QUIC version.
- ✅ Packet number spaces.
- ✅ ACK generation and ACK delay handling.
- ✅ Loss detection.
- ✅ Retransmission.
- ✅ Congestion control baseline.
- ✅ Stream state machines.
- ✅ Bidirectional stream flow control.
- ✅ Unidirectional stream flow control.
- ✅ Connection-level flow control.
- ✅ DATAGRAM send/receive API and maximum size enforcement.
- ✅ Connection close and idle timeout behavior.
- ✅ Error mapping for QUIC transport and application errors.
- ✅ Deterministic in-memory tests for all state machines.

Phase 2 implementation note: this phase delivers reusable deterministic QUIC core
state-machine primitives in `WebTransportQUICCore`. The recovery and congestion
logic is the baseline required for the native client/server path to progress into
HTTP/3 and WebTransport integration. Interop hardening, stress behavior, and draft
test-vector expansion remain in later phases.

Runtime command used for the latest Phase 2 evidence:

```sh
cd Swift
swift test
swift run NativeQUICCoreSpike
./build-release-apple-silicon.sh
```

Latest observed Phase 2 result:

```text
Test run with 57 tests in 0 suites passed
quic-core: connection IDs, versions, ACK/loss, congestion, streams, flow control, datagrams, close, and idle state passed
```

### Phase 3: TLS-for-QUIC Integration — Status: ✅ Completed

Implement or bridge the TLS 1.3 pieces QUIC requires, using Apple crypto and
certificate/trust APIs where they are sufficient and native repo code where Apple
does not expose a required QUIC hook.

- ✅ Create `WebTransportTLSCore` target.
- ✅ TLS transcript and key schedule design.
- ✅ QUIC transport parameter extension handling.
- ✅ ALPN extension encoding/decoding for `h3`.
- ✅ Finished verify-data generation.
- ✅ Typed TLS 1.3 `ClientHello`, `ServerHello`, `EncryptedExtensions`, and
  `Finished` handshake body encoding/decoding.
- ✅ Typed TLS 1.3 `Certificate` and `CertificateVerify` handshake body
  encoding/decoding.
- ✅ TLS 1.3 `supported_versions`, `key_share`, and `signature_algorithms`
  extension encoding/decoding.
- ✅ X25519 ECDHE key-share generation and shared-secret derivation.
- ✅ Handshake secret export into QUIC packet protection.
- ✅ 1-RTT application traffic secret export into QUIC packet protection.
- ✅ Application traffic secret update progression.
- ✅ Prompt-free server identity input model.
- ✅ Prompt-free pinned client trust evaluation model.
- ✅ Certificate and trust failure tests without macOS security prompts.
- ✅ `CertificateVerify` signed-content construction and Security.framework
  verification primitive for in-memory keys.
- ✅ Full TLS handshake flight driver over QUIC CRYPTO frames.

Current proof:

```sh
cd Swift
swift test
swift run NativeQUICCoreSpike
```

Latest observed TLS scaffold result:

```text
tls: CRYPTO flights, X25519, ALPN h3, QUIC transport parameters, Finished verify data, and QUIC handshake/1-RTT keys passed
```

### Phase 4: HTTP/3 Byte Codecs — Status: ✅ Completed

Implement and test:

- ✅ HTTP/3 variable-length integer use over the shared QUIC varint codec.
- ✅ HTTP/3 frame headers.
- ✅ SETTINGS payload encoding/decoding and duplicate/reserved setting rejection.
- ✅ Stream type parsing.
- ✅ Draft constants as a versioned table tied to the protocol bible.
- ✅ WebTransport draft-15 `webtransport-h3` upgrade token.
- ✅ WebTransport-required `SETTINGS_ENABLE_CONNECT_PROTOCOL` and
  `SETTINGS_H3_DATAGRAM` constants.

Current proof:

```sh
cd Swift
swift test --filter HTTP3
swift run NativeQUICCoreSpike
```

Latest observed HTTP/3 codec result:

```text
http3: frame headers, SETTINGS, stream types, draft-15 constants, and QPACK HEADERS passed
```

### Phase 5: Minimal QPACK — Status: ✅ Completed

Implement enough QPACK for WebTransport session establishment:

- ✅ Static table lookup.
- ✅ Literal name and value encoding.
- ✅ Required request pseudo-headers.
- ✅ Required response pseudo-headers.
- ✅ Required WebTransport `:protocol = webtransport-h3` value.
- ✅ Decoder limits and malformed-header errors.
- ✅ Confirm minimal HEADERS frame field sections are QPACK-encoded correctly.

Do not assume QPACK can be skipped. HTTP/3 HEADERS frames require QPACK-encoded
field sections even for a minimal WebTransport handshake.

Current proof:

```sh
cd Swift
swift test --filter QPACK
swift run NativeQUICCoreSpike
```

Latest observed QPACK result:

```text
http3: frame headers, SETTINGS, stream types, draft-15 constants, and QPACK HEADERS passed
```

### Phase 6: HTTP/3 Base Layer — Status: ✅ Completed

Implement:

- ✅ Client control stream.
- ✅ Server control stream.
- ✅ SETTINGS send path.
- ✅ SETTINGS receive and validation path.
- ✅ Request stream lifecycle.
- ✅ HEADERS frame handling.
- ✅ DATA frame rejection or pass-through rules where relevant.
- ✅ GOAWAY handling.
- ✅ HTTP/3 application error mapping.

Keep the feature set narrow. Implement the HTTP/3 features WebTransport requires;
do not build a general-purpose web server first.

Phase 6 implementation note: the base layer is deterministic and intentionally
narrow. It provides the HTTP/3 connection and request-stream state that
WebTransport session establishment needs next: control stream setup, draft-15
WebTransport SETTINGS validation, QPACK HEADERS handling, explicit DATA policy,
GOAWAY state, and HTTP/3 application close mapping.

Current proof:

```sh
cd Swift
swift test
swift run NativeQUICCoreSpike
```

Latest observed HTTP/3 base-layer result:

```text
Test run with 64 tests in 0 suites passed
http3-layer: control streams, SETTINGS, request HEADERS, DATA policy, GOAWAY, and error mapping passed
```

### Phase 7: WebTransport Session Establishment — Status: ✅ Completed

Implement the draft-defined session setup over HTTP/3:

- ✅ Client extended CONNECT request.
- ✅ Required pseudo-headers and protocol header handling.
- ✅ Server acceptance flow.
- ✅ Server rejection flow.
- ✅ Session ID allocation.
- ✅ Session ID validation.
- ✅ Mapping request streams to WebTransport sessions.
- ✅ Version validation.
- ✅ Settings validation.

Phase 7 implementation note: WebTransport session establishment is implemented as
a deterministic layer over the Phase 6 HTTP/3 request stream model. The session ID
is derived from the client-initiated bidirectional CONNECT request stream ID. The
server validates draft-15 WebTransport SETTINGS, required pseudo-headers,
`webtransport-h3`, optional protocol negotiation headers, policy acceptance, and
rejection status. Both client and server map request stream IDs back to session
state.

Current proof:

```sh
cd Swift
swift test
swift run NativeQUICCoreSpike
```

Latest observed WebTransport session result:

```text
Test run with 73 tests in 0 suites passed
webtransport-session: extended CONNECT, pseudo-headers, accept/reject, session IDs, settings, version, and mapping passed
```

### Phase 8: WebTransport Streams — Status: ✅ Completed

Implement:

- ✅ WebTransport bidirectional stream open.
- ✅ WebTransport bidirectional stream accept.
- ✅ WebTransport unidirectional stream open.
- ✅ WebTransport unidirectional stream accept.
- ✅ Stream prefix parsing.
- ✅ Stream prefix serialization.
- ✅ Reset behavior.
- ✅ Stop-sending behavior.
- ✅ Backpressure and receive buffering limits.
- ✅ Session-level ownership of streams.

Current proof:

```sh
cd Swift
swift test
swift build
```

Latest observed Phase 8 result:

```text
webtransport-streams: prefix round-trip for bidirectional/unidirectional markers passed
webtransport-streams: accept/open stream ownership and payload path passed for bidi and uni
webtransport-streams: reset-stream and stop-sending emission validated
webtransport-streams: receive buffering backpressure validated
webtransport-streams: unknown session rejection and ownership checks passed
```

### Phase 9: Datagrams — Status: ✅ Completed

Implement:

- ✅ QUIC datagram support through the native Swift QUIC core.
- ✅ HTTP Datagram/WebTransport datagram mapping required by the draft.
- ✅ Maximum datagram size checks.
- ✅ Per-session datagram demultiplexing.
- ✅ Loss-tolerant receive API.

Current proof:

```sh
cd Swift
swift test
swift build
```

Latest observed datagram result:

```text
webtransport-datagrams: prefix round-trip for sessionID payload framing passed
webtransport-datagrams: send/receive by session works on DATAGRAM frames
webtransport-datagrams: unknown session rejection and per-session limits passed
webtransport-datagrams: datagram frame-size and queue backpressure checks passed
```

### Phase 10: Flow Control and Capsules — Status: ✅ Completed

Implemented:

- ✅ WebTransport flow-control settings initialization.
- ✅ Flow-control capsule codec and payload parser.
- ✅ Session stream limits.
- ✅ Data limits.
- ✅ Blocked notifications.
- ✅ `flowState(for:)` state visibility API.
- ✅ `receiveFlowControlCapsule(...)` and `popFlowControlCapsule(...)` APIs.
- ✅ Capsule-driven limit updates in tests.

Current proof:

```sh
cd Swift
swift test
swift build
```

Latest observed phase 10 result:

```text
webTransportFlowControlCapsulesSerializeAndParseRoundTrip: round-trip and unknown capsule cases passed
webTransportFlowControlRejectsMalformedCapsulePayload: malformed wire payload rejection passed
webTransportFlowControlStreamLimitsEmitStreamsBlockedCapsules: stream limits and blocked capsule emission passed
webTransportFlowControlDataLimitsEmitDataBlockedCapsules: datagram flow-control and dynamic maxData update passed
webTransportFlowControlTracksReceivePayloadAgainstSessionDataLimit: receive-path data flow-control enforcement passed
```

This phase should follow the current draft closely because flow control is where
interoperability bugs become subtle.

### Phase 11: Server and Client Test Environments — Status: ✅ Completed

Create:

- ✅ Prompt-free server CLI.
- ✅ Prompt-free client CLI.
- ✅ Explicit non-interactive TLS identity injection for test environments.
- ✅ Echo tests for streams.
- ✅ Echo tests for datagrams.
- ✅ Close and reset scenario tests.
- ✅ Oversized datagram scenario tests.
- ✅ Malformed frame scenario tests.
- ✅ Rejected-session scenario tests.
- ✅ Loopback tests that run in CI without external services or macOS security
  prompts.

### Phase 12: Interop and Hardening — Status: ✅ Completed

Add:

- ✅ Draft-version test vectors.
- ✅ Fuzz-style codec tests using deterministic generated inputs.
- ✅ Long-running stream stress tests.
- ✅ Long-running datagram stress tests.
- ✅ Concurrency cancellation tests.
- ✅ Certificate failure tests that run without macOS security prompts.
- ✅ Trust failure tests that run without macOS security prompts.
- ✅ API documentation.
- ✅ Examples.

### Phase 13: Draft-15 Compliance Closure (Full Spec Alignment) — Status: ✅ Completed

Phase 1-12 established the native foundation. Phase 13 closed the strict
draft-compliance gap for `draft-ietf-webtrans-http3-15` as mirrored in the
Protocol Bible.

#### Phase 13A: QPACK Full Alignment — Status: ✅ Completed

- [x] Implement dynamic table lifetime and updates needed for realistic header flow.
- [x] Implement Huffman encoding/decoding.
- [x] Implement indexed/dynamic field-line decoding/encoding and robust error paths.
- [x] Expand QPACK tests to cover malformed dynamic references, malformed lengths,
      invalid tables, and header round-trips from draft vectors.
- [x] Complete production encoder-stream/decoder-stream integration for dynamic
      table instructions before declaring full QPACK closure.

#### Phase 13B: Session Termination and Close Semantics — Status: ✅ Completed

- [x] Implement `WT_DRAIN_SESSION` send/receive and session draining behavior.
- [x] Implement `WT_CLOSE_SESSION` send/receive with 32-bit application error
  code + UTF-8 message, FIN semantics, and follow-on stream cleanup.
- [x] Enforce CONNECT stream close semantics as session close equivalent.
- [x] Add stream/datagram stop behavior after termination (`WT_SESSION_GONE`).
- [x] Enforce draft-15 close-message bounds and reset additional CONNECT stream
      data after received close with `H3_MESSAGE_ERROR`.

#### Phase 13C: Buffered Stream/Datagram and ID/Error Path Hardening — Status: ✅ Completed

- [x] Buffer inbound stream/datagram frames until session establishment completes.
- [x] Enforce buffered stream/datagram exhaustion using `WT_BUFFERED_STREAM_REJECTED`.
- [x] Enforce session-id validation (`H3_ID_ERROR`) on invalid/unknown session-id
  references.
- [x] Cover server-side out-of-order ingress before CONNECT arrival, rejected-session
      buffer cleanup, per-session buffer count/byte exhaustion, and connection-level
      pending-buffered-session exhaustion.

#### Phase 13D: Error Mapping and 0-RTT Controls — Status: ✅ Completed

- [x] Add explicit mapping for all required application/transport/session error
  outcomes (including `WT_SESSION_GONE`, `WT_FLOW_CONTROL_ERROR`,
  `WT_REQUIREMENTS_NOT_MET`, `WT_ALPN_ERROR`).
- [x] Enforce 0-RTT rejection for WebTransport CONNECT.
- [x] Enforce immutable resumed-settings requirements for any future 0-RTT path.
- [x] Add explicit reject paths for malformed CONNECT stream data ordering and
  protocol-policy violations.

#### Phase 13E: GOAWAY / Drain Interaction and Shutdown Policy — Status: ✅ Completed

- [x] Treat receipt of GOAWAY as session-shutdown signal where required.
- [x] Ensure late/new session creation behavior and stream gating after GOAWAY.
- [x] Validate mixed drain-close sequences and late datagram/stream behavior.

#### Phase 13F: Flow-Control Edge Cases — Status: ✅ Completed

- [x] Enforce monotonic `WT_MAX_DATA` updates and `WT_MAX_STREAMS` state behavior.
- [x] Validate closed-session stream/data accounting (post-close behavior).
- [x] Expand flow-control tests for blocked/capacity and malicious-order updates.
- [x] Verify repeated blocked data/stream attempts do not advance accounting or
      duplicate queued blocked-flow capsules.

#### Phase 13G: TLS/QUIC Handshake Integration Completion — Status: ✅ Completed

- [x] Integrate complete handshake lifecycle into one production-like connection
  state machine.
- [x] Tie `WT_CLOSE_SESSION` and `CONNECTION_CLOSE` behavior into consistent error
  propagation.
- [x] Expand key update and final-size accounting into close/error pathways.
- [x] Cover lifecycle, premature key update, application close, first-close
      preservation, and final-size close mapping in Swift tests and
      `NativeQUICCoreSpike`.

#### Phase 13H: Security Prompt-Proof Hardening Validation — Status: ✅ Completed

- [x] Verify no authentication prompts across all session establishment and
  termination scenarios.
- [x] Add negative tests for wrong ALPN, bad origin, wrong settings, and trust
  failures with deterministic non-interactive outcomes.
- [x] Cover wrong negotiated/offered ALPN (`WT_ALPN_ERROR`), rejected origins
      (`WT_REQUIREMENTS_NOT_MET`), invalid WebTransport SETTINGS (`H3_SETTINGS_ERROR`),
      and valid-certificate wrong-pin trust failure without Keychain prompts.

#### Phase 13I: Test Environment Expansion and Spec Matrix — Status: ✅ Completed

- [x] Expand `LibrarySmokeClient/LibrarySmokeServer` with close/drain, rejection,
  backpressure, ordering, and multi-session matrix scenarios.
- [x] Add protocol matrix checklist in `Protocol-Bible`/tracker linking every draft
  requirement to tests.
- [x] Add a strict pass/fail compliance matrix before declaring 100% complete.
- [x] Run the matrix from `NativeQUICCoreSpike` and cover it in
      `WebTransportPhase13Tests`.

#### Phase 13J: Compliance Definition of Done — Status: ✅ Completed

- [x] All draft sections below are represented by passing tests and explicit
  documented behavior:
  - Session establishment and application protocol negotiation
  - Streams and datagrams (including buffered ingress and rejection behavior)
  - Session close/drain behavior
  - Flow-control and error codes
  - H3 control and request stream constraints
  - Security and identity handling without prompts
- [x] Update this tracker so every required phase/step in this section is marked
  ✅ before external milestone handoff.
- [x] Add executable `WebTransportDraft15ComplianceMatrix` coverage and run it
      from `NativeQUICCoreSpike`.

Execution rule for this phase: Phase 13 is complete because every unchecked item
is resolved and the plan is synchronized as the current source of truth.

### Production Readiness Audit — Status: ✅ Completed

The 2026-06-19 production-readiness audit verified that the Swift draft-15 core
compliance matrix builds and passes, then landed targeted correctness and
hardening fixes. The follow-up closure pass resolved the go-live blockers and
published the production Swift package surface.

Completed during the audit:

- [x] Encode/decode WebTransport DATAGRAM prefixes with the HTTP Datagram Quarter
      Stream ID rather than the raw CONNECT stream ID.
- [x] Raise `WT_CLOSE_SESSION` message validation to the draft-15 8192-byte bound.
- [x] Reject duplicate TLS extension types.
- [x] Make WebTransport SETTINGS validation role-sensitive so servers do not
      require clients to send `SETTINGS_ENABLE_CONNECT_PROTOCOL`.
- [x] Bound public ACK set expansion and avoid expanding attacker-controlled ACK
      ranges during loss recovery.
- [x] Validate UDP receive buffer/timeout inputs and serialize blocking receive
      calls.
- [x] Reject `WT_MAX_STREAMS_BIDI` and `WT_MAX_STREAMS_UNI` values above `2^60`.

Completed before production handoff:

- [x] Publish the production `WebTransport` client/server package product and
      Swift concurrency facade.
- [x] Add shared `WebTransportClient` / `WebTransportServer` CLI conformance
      scenarios with JSON/human output and failure logs.
- [x] Gate authoritative TLS/QUIC application-key readiness on certificate trust,
      `CertificateVerify`, `Finished`, ALPN `h3`, and QUIC transport parameters,
      or keep the current state object documented as a primitive only.
- [x] Refactor WebTransport flow control to distinguish disabled, zero, and
      unlimited states and close receive-side advertised-limit violations with
      `WT_FLOW_CONTROL_ERROR`.
- [x] Complete stream reset app-error remapping and `RESET_STREAM_AT` behavior.
- [x] Complete RFC 9204 QPACK dynamic Base/post-Base semantics and vectors.
- [x] Replace ad hoc `WT-Protocol` / `WT-Available-Protocols` parsing with
      Structured Fields parsing and serialization.
- [x] Drop excess buffered datagrams and emit the required stream close/reset
      action for excess buffered streams.
- [x] Remove spike executables from the production release surface and harden the
      release script against stale binaries.

## Risk Register

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Network.framework QUIC does not expose a required primitive | Blocks the Apple QUIC adapter path, not the project | Implement the missing primitive natively in repo source using Apple OS/crypto services |
| Apple crypto APIs do not expose a TLS-for-QUIC hook we need | Delays native QUIC handshake | Implement the missing TLS-for-QUIC primitive in auditable Swift source, still with no third-party code |
| HTTP/3 requires more QPACK behavior than expected | Delays handshake milestone | Build QPACK as a real internal module with strong tests |
| Native QUIC server/client behavior diverges | Breaks loopback and interop | Drive implementation from shared packet traces and in-memory transport tests |
| Draft changes before RFC publication | Rework protocol constants and tests | Track draft number in the `Protocol-Bible` wiki page and tests |
| Swift concurrency hides backpressure bugs | Memory growth and latency issues | Use bounded buffers and explicit flow-control tests |
| TLS certificate setup is cumbersome for local testing | Poor developer experience | Require explicit prompt-free identity injection and keep test identities in memory |

## First Milestone Definition of Done

The first milestone is complete only when:

- `Swift/Package.swift` exists.
- Phase 1A records the Network.framework QUIC adapter audit result.
- Phase 1B native Swift QUIC core target exists.
- A prompt-free local native Swift QUIC server and client can exchange packets over
  Apple-provided UDP I/O.
- The native Swift QUIC core proves stream frame exchange and DATAGRAM frame
  exchange on the same connection.
- The native Swift QUIC core proves WebTransport stream framing, ownership, and reset/stop-sending behavior as part of Phase 8.
- The native Swift QUIC core proves per-session WebTransport datagram routing and
  bounded datagram receive queue behavior as part of Phase 9.
- The native Swift QUIC core proves WebTransport per-session flow-control limits and
  blocked-notification behavior as part of Phase 10.
- The native Swift QUIC core proves reset, stop-sending, connection close, and
  application error-code frame behavior.
- The transport path can carry HTTP/3 stream types and WebTransport stream prefixes
  exactly as the current draft requires.
- The result uses only Apple and Xcode-provided libraries.
- No code path creates, imports, searches, or mutates keychains, and no macOS
  security prompt is triggered.
- The wiki documents any Apple API limitations found.

## References

- IETF WebTransport over HTTP/3 draft:
  <https://datatracker.ietf.org/doc/draft-ietf-webtrans-http3/>
- Apple Network framework:
  <https://developer.apple.com/documentation/network>
- Apple `NWProtocolQUIC`:
  <https://developer.apple.com/documentation/network/nwprotocolquic>
- Apple HTTP/3 technote:
  <https://developer.apple.com/documentation/technotes/tn3102-http3-in-your-app>
- Apple networking API selection technote:
  <https://developer.apple.com/documentation/technotes/tn3151-choosing-the-right-networking-api>
