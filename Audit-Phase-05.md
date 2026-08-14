# Audit Phase 05 — line-by-line protocol review

Working record of the line-by-line read of the protocol core against
`draft-ietf-webtrans-http3-16`, RFC 9114, RFC 9204 and RFC 9000. Phase 05 exists
because fuzzing, sanitizers and the conformance suite prove different things:
they show that no input crashes a parser and that the implementation agrees with
itself. Only reading against the specification shows whether that agreement is
correct.

## Method

Every candidate is checked before it is called a defect. An earlier candidate in
`WebTransportFlowControl.swift` — that an `unlimited` limit could be replaced by
a finite one — turned out to be a misreading: `unlimited` means "no limit
communicated yet", not "infinity", and an existing test asserted the intended
behaviour. It was reverted. Dismissed candidates are recorded here alongside
confirmed ones, because "checked and not a bug" is a result worth keeping.

Two mechanical hazards, both encountered repeatedly:

- Changing a stored property of a public struct and rebuilding incrementally
  produces a layout mismatch that link-errors or segfaults. Run
  `swift package clean` after such a change.
- A killed test process leaves `/tmp/webtransport-loopback-tests.dirlock`
  behind. Every later run then waits out a 180 second timeout and six loopback
  tests fail. Remove it; the holder pid in the error message will be dead.
- `swift build` locally does not use `-warnings-as-errors`; CI does. A warning is
  therefore invisible locally and fatal on CI. Verify with the flags CI uses:

  ```sh
  swift build -Xswiftc -warnings-as-errors -Xswiftc -strict-concurrency=complete \
    -Xswiftc -require-explicit-sendable
  swift test  -Xswiftc -warnings-as-errors -Xswiftc -strict-concurrency=complete \
    -Xswiftc -require-explicit-sendable
  ```

  This is not only a tidiness issue. CI was red for seven commits before anyone
  looked, and the unused-variable warning that broke the build was the visible
  end of a fix that had silently been applied to the wrong call site.

## Progress

| File | Lines | Status |
| --- | --- | --- |
| `WebTransportSession.swift` | 1883 | Complete |
| `WebTransportInteroperableNetworkRuntime.swift` | 2100 | Connection setup, accept path and inbound stream delivery read. |
| `QPACK.swift` | 876 | Static and dynamic table, field-section decode, and Base resolution read. Encoder-stream instructions, string literals and integer decoding not yet read. |
| `QUICCoreState.swift` | 818 | Not started |
| `WebTransportTLSCore/` | 1708 | Not started |

## Confirmed and fixed

**A manager ignored its own settings profile.** `receivePeerControlStream`
forwarded the bytes but not the profile, so validation always used the parameter
default of `draft16Strict`. A manager configured for an earlier revision still
rejected the peers that profile exists to accept; a browser does not send
`SETTINGS_WT_ENABLE_WEBTRANSPORT`. The shipped runtime calls the underlying
method directly and was unaffected, so this only reached callers of the core
module.

**Advertised and enforced datagram ceilings disagreed.** The QUIC layer
advertises `max_datagram_frame_size` 65535 while the session manager enforced its
own 1200 default, so a peer honouring exactly what it was told was rejected.
Raising the enforced ceiling alone made it worse: oversized sends were then
accepted and silently lost. One value was answering two questions. Receive must
match what was advertised; send must stay inside the 1200 bytes a QUIC path is
guaranteed to carry, because a DATAGRAM cannot be fragmented. They are now
separate, with send defaulting to `min(receive, 1200)`.

**Terminated session and stream state was retained forever.** Nothing pruned
`sessionsByID`, `closedStreamSessionIDsByStreamID` or the per-session maps. A
tombstone holds the peer's own authority and path, a CONNECT field section may be
16 KB, and session admission caps concurrent sessions only — and only when flow
control is not negotiated. A peer could open and close sessions on one connection
indefinitely. Retention is now bounded and evicts oldest first.

**The datagram ceiling fix was applied to the wrong call site.** The first
attempt matched the client construction twice, so the server's session manager
never received the advertised ceiling and went on enforcing 1200 while the QUIC
layer advertised 65535 — the very defect the change was meant to remove. The
end-to-end check did not catch it because it exercised the send path, where the
cap is deliberately 1200, so the observed behaviour was identical either way.
Found only when a compiler warning about the now-unused local broke CI. Worth
remembering when verifying a fix: exercise the side the defect was actually on.

**Malformed subprotocol headers were downgraded, not rejected.** Both
`wt-protocol` and `wt-available-protocols` were parsed with `try?`, so a peer
that sent the header and got it wrong was treated as one that had said nothing,
leaving the ends disagreeing about which subprotocol was in force.

**QPACK Required Insert Count is not wrapped.** RFC 9204 section 4.5.1.1 encodes
it as `ReqInsertCount % (2 * MaxEntries) + 1`, decoded back using the peer's
advertised table capacity. Both ends here use the raw value, so they agree with
each other and would disagree with a conforming peer by at least one whenever a
dynamic reference is present.

Documented rather than fixed, and the reasoning matters. It is unreachable as
shipped: this implementation never advertises
`SETTINGS_QPACK_MAX_TABLE_CAPACITY`, so a conforming peer must not use the
dynamic table toward it and always sends zero, and the encoding path used for
real traffic passes no dynamic table. Chrome interoperates for that reason, not
because the encoding agrees. A correct fix must thread the negotiated capacity
through to derive MaxEntries, and cannot be validated against any real peer until
a non-zero capacity is advertised — so shipping one would be an unverifiable
rewrite of a wire encoding. It is a prerequisite for ever enabling the dynamic
table, and that is where it will matter.

**Inbound QUIC streams were dropped when they arrived before anything was
listening.** Both roles attached the `inboundStreams` handler after the
connection had been started — on the server, after the connection had been
accepted, started, queued, dequeued and found ready. A peer opens its HTTP/3
control stream the instant its own handshake completes, which lands squarely in
that window, and Network.framework does not replay streams that arrive before a
handler exists. The stream was gone: both ends then waited for each other until
the operation timed out. The handler is now attached before `start()` and, on the
server, carried along with the connection it belongs to.

**A timed-out wait for a stream left its claim behind.** The queue raced each
wait against a timer and abandoned the loser, so a caller that timed out stayed
parked in the waiter list and the next stream to arrive was handed to it and
dropped. `acceptBidirectionalStream` is public and polls with a timeout, so an
application doing exactly what the API invites could lose a stream the peer had
genuinely opened. Entering the wait also required a task hop, which is a
suspension during which a stream could be queued and then never noticed. The
timeout now resumes one identified waiter through the actor instead of racing it,
so a waiter is resumed exactly once and the queue is re-checked in the same actor
step that parks.

Measured on loopback with the CLI client and server, 12 second timeouts:

| Revision | Failed sessions |
| --- | --- |
| Before | 16 / 300 |
| After | 3 / 500 |

## Still failing, and not yet explained

Roughly 0.6% of loopback sessions still fail, in two shapes. Both predate the
fixes above — the "before" row includes them — so neither is a regression, and
neither is fixed:

- The peer's control stream is never delivered to the handler at all, even though
  the handler was attached before the connection started and the later QPACK
  streams on the same connection do arrive. Since arming cannot be observed from
  outside `inboundStreams`, this could not be pinned down. Reordering does not
  move it: attaching before `start()` and attaching immediately after it measured
  3/500 and 2/500, which is the same number.
- `unknown WebTransport stream marker: 0` — an HTTP/3 control stream reaching
  WebTransport stream ingestion, which parses its type byte as a session marker.
  Seen twice in 300 sessions before the fixes and once in 500 after.

Both need a reproduction before a fix is attempted; guessing at a wire-level race
is how the datagram fix above ended up on the wrong call site.

## Checked and dismissed

- `removeFirst` in the connect-stream capsule loop: `bytesConsumed` is bounded by
  the input and always at least two, so it can neither trap nor spin.
- `QUICByteCursor` over a re-sliced `Data`: it starts from `startIndex`, so the
  usual non-zero-offset trap does not apply.
- Buffering a stream for a closed session: `sessionForIngressOrPending` rejects
  closed and rejected sessions first.
- `promoteBufferedStreams` leaking a buffered-session slot when it fails
  mid-loop: both receive-side reservation failures close the session, and
  `terminateAssociatedStreams` clears the list.
- Flow-control credit not released by `popStreamPayload`: correct, because
  `MAX_DATA` is cumulative rather than concurrent.
- QPACK Base resolution: correct in both directions —
  `ReqInsertCount - DeltaBase - 1` with the sign bit set and
  `ReqInsertCount + DeltaBase` without, each guarded against underflow and
  overflow.
- QPACK relative and post-Base dynamic references: correct per section 3.2.5,
  with eviction detected against the live entry count rather than assumed.

## Observations, not defects

- `writableSession` permits opening new streams while a session is `draining`.
  The draft says a peer "SHOULD avoid" this, so it is lenient rather than wrong.
- `WebTransportSessionManager` is public and large. Several defects above were
  reachable only through it and not through the shipped runtime, which is worth
  remembering when judging severity: the blast radius is embedders, not this
  repository's own server.
