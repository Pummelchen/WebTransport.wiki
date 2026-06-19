# Protocol Bible

The project bible for WebTransport protocol behavior is the latest IETF
`draft-ietf-webtrans-http3` document until it is replaced by a final RFC.

Canonical reference:

<https://datatracker.ietf.org/doc/draft-ietf-webtrans-http3/>

As of 2026-06-19, the datatracker page identifies the current draft as
`draft-ietf-webtrans-http3-15`, an active Internet-Draft with intended RFC status
of Proposed Standard.

## Authority Rules

- Follow the latest revision listed on the canonical datatracker page.
- Treat the final RFC as authoritative once the draft is published as an RFC.
- Treat older draft versions as historical reference only.
- Treat browser behavior, sample code, blog posts, and local notes as secondary
  evidence only.
- If an implementation detail conflicts with the current draft, the draft wins
  unless the project explicitly documents a temporary compatibility exception.

## Update Rules

When a new draft revision appears:

1. Review normative changes and protocol wire-format changes.
2. Update implementation milestones and test vectors affected by the revision.
3. Update this page and the wiki Home page with the new draft number and review date.
4. Record any intentional temporary divergence in the affected implementation folder.

## Implementation Rules

- Protocol constants, frame formats, stream rules, session setup, datagram behavior,
  flow control, error codes, and security requirements must trace back to the current
  draft or final RFC.
- Swift, C99, and C++ implementations should expose language-native APIs, but their
  wire behavior must remain aligned with the same protocol reference.
- Tests should name the draft revision they were written against when they validate
  draft-specific behavior.

## Swift Draft-15 Compliance Matrix

This matrix tracks the current Swift implementation against Phase 13 closure work.
It is not a final compliance claim until Phase 13J is complete.

| Area | Current Swift coverage | Primary tests |
| --- | --- | --- |
| Session establishment and application protocol negotiation | Extended CONNECT request/response validation, protocol selection, rejection paths, duplicate negotiation field rejection | `WebTransportSessionTests` |
| QPACK field sections and streams | Static references, literal fields, RFC 7541 Huffman strings, dynamic table context references, encoder-stream instructions, decoder-stream instructions, capacity eviction, malformed dynamic references and decoder limits | `QPACKTests` |
| Streams and datagrams | WebTransport stream prefixes, bidirectional/unidirectional ownership, per-session datagram routing, bounded receive buffers, client/server early ingress buffering before session acceptance, rejected-session buffer cleanup, per-session and connection-level buffered ingress exhaustion | `WebTransportStreamTests`, `WebTransportDatagramTests`, `WebTransportPhase13Tests` |
| Session close/drain behavior | `WT_DRAIN_SESSION`, `WT_CLOSE_SESSION`, CONNECT stream finish-as-close, close-result FIN/STOP_SENDING actions, post-close `WT_SESSION_GONE` gating, stream/datagram cleanup, close-message bounds, `H3_MESSAGE_ERROR` reset for additional CONNECT stream data after received close | `WebTransportPhase13Tests`, `WebTransportFlowControlTests` |
| Flow control and error codes | Initial SETTINGS-derived limits, `WT_MAX_*` and deduplicated blocked capsules, monotonic max updates, non-mutating failed capacity attempts, closed-session accounting rejection, explicit draft error mapping to connection/stream/close-session outcomes, flow-control error mapping, H3 ID error mapping | `WebTransportFlowControlTests`, `WebTransportPhase13Tests` |
| H3 control and request stream constraints | SETTINGS validation, remembered SETTINGS compatibility checks for accepted 0-RTT paths, GOAWAY handling, request stream lifecycle, DATA policy rejection/buffering, malformed CONNECT data-ordering rejection, request-only frame rejection on control streams | `HTTP3ConnectionTests`, `HTTP3CoreTests`, `WebTransportPhase13Tests` |
| Security and identity handling without prompts | In-memory identity/trust inputs, deterministic trust failures, no keychain search/import/mutation in test paths | `WebTransportTLSCoreTests` |

Open Swift Phase 13 closure items:

- Complete production-like TLS/QUIC/HTTP3/WebTransport connection lifecycle.
- 0-RTT immutable resumed-settings validation if a 0-RTT path is added.
- Library smoke client/server matrix expansion for close/drain, ordering,
  rejection, backpressure, and multi-session scenarios.
