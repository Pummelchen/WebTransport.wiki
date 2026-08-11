# Security and Trust

WebTransport processes untrusted command-line, environment, TLS, QUIC, HTTP/3, QPACK, capsule, stream, and datagram input. Security-sensitive changes require negative tests and explicit review of limits, state transitions, logs, and error surfaces.

Report vulnerabilities privately through the [GitHub security advisory form](https://github.com/Pummelchen/WebTransport/security/advisories/new). Do not disclose vulnerability details in a public issue.

## Session admission

The package does not implement application user authentication. Server admission can enforce:

- CONNECT authority and path;
- optional origin;
- supported WebTransport subprotocols;
- required HTTP/3 and WebTransport settings;
- listener binding policy.

Applications remain responsible for their own identity, authorization, abuse prevention, and rate limiting.

## Certificate trust

- Platform system trust is the default client policy.
- Local self-signed trust is intended only for tests and local development.
- It must be selected explicitly and is rejected before connection for non-loopback hosts.
- Accepted loopback names are `localhost`, `127.0.0.1`, and `::1`.

Do not broaden local self-signed behavior or make it implicit without a dedicated security review.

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
- Keep development trust modes explicit and loopback-only.
- Keep public errors and logs free of peer payloads, secrets, and sensitive identifiers.
- Add negative tests for rejected trust, malformed input, exhaustion, replay, and lifecycle races when those paths change.
