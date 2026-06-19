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
Phase 13J completed the Swift draft-15 core compliance closure. A production
readiness audit on 2026-06-19 found additional go-live blockers; the follow-up
closure pass resolved them and future RFC/draft changes still require a fresh
review.

| Area | Current Swift coverage | Primary tests |
| --- | --- | --- |
| Session establishment and application protocol negotiation | Extended CONNECT request/response validation, protocol selection, rejection paths, duplicate negotiation field rejection | `WebTransportSessionTests` |
| QPACK field sections and streams | Static references, literal fields, RFC 7541 Huffman strings, dynamic table context references, encoder-stream instructions, decoder-stream instructions, capacity eviction, malformed dynamic references and decoder limits | `QPACKTests` |
| Streams and datagrams | WebTransport stream prefixes, bidirectional/unidirectional ownership, per-session datagram routing, bounded receive buffers, client/server early ingress buffering before session acceptance, rejected-session buffer cleanup, per-session and connection-level buffered ingress exhaustion | `WebTransportStreamTests`, `WebTransportDatagramTests`, `WebTransportPhase13Tests` |
| Session close/drain behavior | `WT_DRAIN_SESSION`, `WT_CLOSE_SESSION`, CONNECT stream finish-as-close, close-result FIN/STOP_SENDING actions, post-close `WT_SESSION_GONE` gating, stream/datagram cleanup, close-message bounds, `H3_MESSAGE_ERROR` reset for additional CONNECT stream data after received close | `WebTransportPhase13Tests`, `WebTransportFlowControlTests` |
| Flow control and error codes | Initial SETTINGS-derived limits, `WT_MAX_*` and deduplicated blocked capsules, monotonic max updates, non-mutating failed capacity attempts, closed-session accounting rejection, explicit draft error mapping to connection/stream/close-session outcomes, flow-control error mapping, H3 ID error mapping | `WebTransportFlowControlTests`, `WebTransportPhase13Tests` |
| H3 control and request stream constraints | SETTINGS validation, remembered SETTINGS compatibility checks for accepted 0-RTT paths, GOAWAY handling, request stream lifecycle, DATA policy rejection/buffering, malformed CONNECT data-ordering rejection, request-only frame rejection on control streams | `HTTP3ConnectionTests`, `HTTP3CoreTests`, `WebTransportPhase13Tests` |
| Security and identity handling without prompts | In-memory identity/trust inputs, deterministic trust failures, no keychain search/import/mutation in test paths | `WebTransportTLSCoreTests` |
| Library smoke matrix | `LibrarySmokeClient`/`LibrarySmokeServer` in-memory scenarios for close/drain, rejection, backpressure, early-ingress ordering promotion, and multi-session isolation | `WebTransportPhase13Tests`, `NativeQUICCoreSpike` |
| CLI conformance harness | `WebTransportClient --scenario all` and `WebTransportServer --scenario all` run 35 executable scenarios across setup, settings, QPACK, datagrams, streams, close/drain, flow control, errors, GOAWAY, security negatives, multi-session behavior, and release-surface checks with failure logs | `WebTransportCLIConformance`, `WebTransportClient`, `WebTransportServer` |

## Swift Production Readiness Audit

The 2026-06-19 audit landed these protocol and hardening fixes:

- The public Swift `WebTransport` package product now exposes async
  client/server/session APIs, with `WebTransportClient` and
  `WebTransportServer` CLI products for deterministic app-style validation.
- The CLI products now share a conformance harness: `--scenario all` runs the
  full protocol matrix and writes failure summaries under `.webtransport-cli-logs/`
  or a caller-supplied `--log-dir`.
- WebTransport DATAGRAM prefixes now use the HTTP Datagram Quarter Stream ID.
- `WT_CLOSE_SESSION` message bounds now allow the draft-15 8192-byte maximum.
- TLS extension-list decoding rejects duplicate extension types.
- HTTP/3 WebTransport SETTINGS validation is role-sensitive for client versus
  server peers.
- QUIC ACK loss recovery avoids expanding attacker-controlled ranges, and public
  ACK set expansion is bounded.
- UDP receive validates buffer/timeout inputs and serializes blocking receives.
- `WT_MAX_STREAMS_BIDI` and `WT_MAX_STREAMS_UNI` values above `2^60` are rejected.
- `TLSQUICConnectionState` is documented as a deterministic TLS-for-QUIC
  primitive rather than an authoritative production peer-authentication gate.
- WebTransport flow control now distinguishes disabled, explicit zero, and
  unlimited states, and receive-side advertised-limit violations close the
  session with `WT_FLOW_CONTROL_ERROR`.
- Stream reset paths now remap 32-bit WebTransport application errors and use
  `RESET_STREAM_AT` for data-stream resets.
- QPACK dynamic Base/post-Base field-line decoding follows RFC 9204 semantics
  and has dedicated vectors.
- `WT-Protocol` and `WT-Available-Protocols` now use Structured Fields parsing
  and serialization.
- Excess buffered datagrams are dropped, while excess buffered streams produce
  the required reset action.
- Spike executables are no longer production package products, and release
  packaging cleans/rejects stale spike binaries.

## Swift Phase 13 Strict Pass/Fail Matrix

This table is the Phase 13J pass/fail gate. It records every major draft-15
requirement family with executable Swift coverage and documented behavior.
The same six required families are represented by the executable
`WebTransportDraft15ComplianceMatrix` and
`webTransportDraft15ComplianceDefinitionOfDoneIsExplicitAndPassing`.

| Requirement family | Status | Evidence |
| --- | --- | --- |
| Session establishment and application protocol negotiation | PASS | `WebTransportSessionTests`, `WebTransportPhase13Tests`, `WebTransportDraft15ComplianceMatrix` |
| Streams and datagrams, including buffered ingress and rejection behavior | PASS | `WebTransportStreamTests`, `WebTransportDatagramTests`, `WebTransportPhase13Tests`, `WebTransportLibrarySmokeMatrix`, `WebTransportDraft15ComplianceMatrix` |
| Session close/drain behavior | PASS | `WebTransportPhase13Tests`, `WebTransportLibrarySmokeMatrix`, `WebTransportDraft15ComplianceMatrix` |
| Flow-control and error codes | PASS | `WebTransportFlowControlTests`, `WebTransportPhase13Tests`, `WebTransportDraft15ComplianceMatrix` |
| H3 control and request stream constraints | PASS | `HTTP3ConnectionTests`, `HTTP3CoreTests`, `WebTransportPhase13Tests`, `WebTransportDraft15ComplianceMatrix` |
| Security and identity handling without prompts | PASS | `WebTransportTLSCoreTests`, `WebTransportPhase13Tests`, `WebTransportDraft15ComplianceMatrix` |
| QPACK field-section handling required for WebTransport HEADERS | PASS | `QPACKTests` |
| TLS/QUIC handshake, key update, and close/error integration | PASS | `WebTransportTLSCoreTests`, `NativeQUICCoreSpike` |
| Library smoke client/server matrix scenarios | PASS | `WebTransportLibrarySmokeMatrix`, `NativeQUICCoreSpike` |
| CLI client/server conformance scenarios | PASS | `WebTransportClient --scenario all`, `WebTransportServer --scenario all` |

Swift production-readiness closure status: all audit closure items are complete
for the draft-15 Swift package surface.
