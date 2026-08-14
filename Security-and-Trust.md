# Security and Trust

WebTransport processes untrusted command-line, environment, TLS, QUIC, HTTP/3, QPACK, capsule, stream, and datagram input. Security-sensitive changes require negative tests and explicit review of limits, state transitions, logs, and error surfaces.

Report vulnerabilities privately through the [GitHub security advisory form](https://github.com/Pummelchen/WebTransport/security/advisories/new). Do not disclose vulnerability details in a public issue.

## Session admission

The package does not implement application user authentication. Server admission can enforce:

- CONNECT authority and path;
- optional origin;
- supported WebTransport subprotocols;
- required HTTP/3 and WebTransport settings;
- listener binding policy;
- concurrent connection count and an optional connection rate limit.

Applications remain responsible for their own identity and authorization. Basic
abuse resistance is now available at the listener through
`WebTransportAdmissionPolicy`, which caps concurrency and optionally rate-limits
newly accepted connections. The rate limit is separate from the concurrency cap
on purpose: a peer that connects and disconnects rapidly never raises the
concurrent count while still forcing unbounded handshake work. Refusal happens
in the accept callback before the handshake is driven.

`WebTransportTransportLimits` bounds what a peer can make the server commit
before authenticating anything — roughly `initialMaxData` plus
`initialMaxBidirectionalStreams` times the per-stream window, per connection.
Raising throughput limits without lowering the concurrency cap raises the
worst-case footprint with it.

## Certificate trust

Client policy:

- Platform system trust is the default.
- Local self-signed trust is intended only for tests and local development.
- It must be selected explicitly and is rejected before connection for non-loopback hosts.
- Accepted loopback names are `localhost`, `127.0.0.1`, and `::1`.

Server identity:

- `WebTransportServerIdentity` supplies the listener's certificate, as a PKCS#12
  bundle or an explicit DER chain with a matching private key.
- The default is an ephemeral development certificate that is **refused on any
  non-loopback bind address**. A self-signed certificate cannot be validated by
  any peer for a routable name, so binding one publicly would otherwise produce a
  server that works locally and fails for every real client.
- The development certificate is regenerated per construction, so its fingerprint
  is not stable across restarts and cannot be used as a pin.
- Undersized RSA keys (below 2048 bits) are rejected.
- Certificate generation fails rather than degrading when the CSPRNG fails.

Do not broaden local self-signed behavior, make it implicit, or relax the
non-loopback refusal without a dedicated security review.

## Sensitive material

Never commit or emit through public logs and errors:

- credentials, private keys, or production certificates;
- TLS secrets or QUIC packet-protection material;
- packet captures containing sensitive data;
- packet bytes or application datagram payloads;
- QUIC connection identifiers or raw WebTransport session identifiers;
- peer-controlled close reason text.

The high-level API provides opt-in sanitized events and redacted public error descriptions. Preserve those guarantees when adding observability.

## Review-sensitive source

| Area | Primary concern |
| --- | --- |
| `WebTransportNetworkRuntime` | Trust policy, endpoints, timeouts, concurrency, and lifecycle. |
| `WebTransportHTTP3Core` | Peer-controlled parsing, limits, session policy, and flow control. |
| `WebTransportQUICCore` | Wire parsing, transport parameters, packet/frame state, and bounds. |
| `WebTransportTLSCore` | Certificate verification, handshake readiness, keys, and exporter state. |
| `WebTransportCryptoApple` | QUIC key derivation and packet protection. |
| `WebTransportUDPApple` | Low-level binding and the loopback-only invariant. |
| CLI entry points and `Swift/*.sh` | Endpoint/trust arguments, external tools, artifacts, and environment input. |

## Required invariants

- Keep parser, buffer, stream, datagram, and flow-control limits explicit.
- Fail deterministically on malformed input and invalid state transitions.
- Keep real network sessions packet-only unless the architecture deliberately changes.
- Never introduce interactive certificate or keychain prompts.
- Keep development trust modes explicit and loopback-only, and keep the
  development server certificate refused on non-loopback binds.
- Keep public errors and logs free of peer payloads, secrets, and sensitive identifiers.
- Never close an HTTP/3 critical stream. Control and QPACK encoder/decoder
  streams must stay open for the life of the connection; a peer that observes a
  FIN or STOP_SENDING on one closes the connection with H3_CLOSED_CRITICAL_STREAM.
  Releasing the handle is enough to trigger this, because the transport then
  finishes the stream, which a peer cannot distinguish from closing it on purpose.
- Do not turn peer-controlled parse failures into a fallback. A malformed input
  that a peer asserted is a protocol violation, not an absent one.
- Add negative tests for rejected trust, malformed input, exhaustion, replay, and lifecycle races when those paths change.
- Fuzz any new parser that consumes peer bytes; see the peer-input fuzz suite.
