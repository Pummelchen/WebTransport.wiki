# Security and Trust

This project implements network protocols, TLS and QUIC behavior, HTTP/3 and QPACK parsing, WebTransport sessions, streams, datagrams, and command-line/runtime surfaces. Treat network peer input and command-line or environment input as untrusted.

Report vulnerabilities privately through the repository's [security advisory form](https://github.com/Pummelchen/WebTransport/security/advisories/new). Do not publish vulnerability details in a GitHub issue.

## Session admission

The library does not provide an application user-authentication system. Server admission is based on protocol and session checks, including CONNECT authority, path, optional origin, subprotocol selection, and required HTTP/3 WebTransport settings.

The primary policy implementation is `Swift/Sources/WebTransportHTTP3Core/WebTransportSession.swift`.

## Certificate trust

- Platform system trust is the default client policy.
- Local self-signed trust is intended for tests and local development.
- Local self-signed trust must be selected explicitly.
- It is rejected before connection for non-loopback hosts.
- Accepted loopback hosts are `localhost`, `127.0.0.1`, and `::1`.

Do not broaden the local self-signed policy without explicit security review.

## Sensitive material

Do not commit, expose, or add to public logs:

- private access data or credentials
- private keys or production certificates
- TLS secrets or QUIC packet-protection material
- packet captures containing secrets
- packet bytes or peer datagram payloads
- QUIC connection identifiers or raw WebTransport session identifiers
- peer-controlled close reason text

The public API provides opt-in sanitized logging and redacted error descriptions. Preserve those guarantees when adding events or errors.

## Review-sensitive areas

| Path | Security concern |
| --- | --- |
| `Swift/Sources/WebTransportNetworkRuntime/` | Trust policy, endpoint parsing, sessions, timeouts, and concurrency. |
| `Swift/Sources/WebTransportTLSCore/` | Certificate verification, handshake state, and key schedule. |
| `Swift/Sources/WebTransportCryptoApple/` | QUIC key derivation and packet protection. |
| `Swift/Sources/WebTransportHTTP3Core/` | Peer-controlled parsing, resource limits, session policy, and flow control. |
| `Swift/Sources/WebTransportQUICCore/` | Wire parsing, transport parameters, packet and frame state. |
| `Swift/Sources/WebTransportUDPApple/QUICUDPPort.swift` | Low-level UDP binding and loopback-only invariant. |
| Client and server entrypoints | Endpoint, transport, trust, and session policy arguments. |
| `Swift/*.sh` | External endpoints, downloaded dependencies, proof artifacts, and release behavior. |

## Required invariants

- Keep parser and buffer limits explicit.
- Fail deterministically on malformed input.
- Keep real network sessions packet-only unless the architecture deliberately changes.
- Do not add interactive certificate or trust prompts.
- Do not make test-only trust modes implicit for real endpoints.
- Keep public errors and logs free of peer payload details and sensitive identifiers.
- Add negative tests for rejected trust, malformed input, limit exhaustion, and invalid state transitions when those paths change.
