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
| `QPACK.swift` | 898 | Complete |
| `QUICCoreState.swift` | 818 | Complete |
| `WebTransportTLSCore/` | 1708 | Complete |

`QPACK.swift` is finished. Prefixed-integer decoding bounds its shift before
applying it and checks for overflow before accumulating; string literals bound
their length against the buffer before allocating; every encoder- and
decoder-stream instruction matches the bit patterns in RFC 9204 sections 4.3 and
4.4, and the decode dispatch tests those patterns in the right order. Two
candidates were checked and dismissed: a peer cannot drive the dynamic table
beyond the capacity it was given, because `setCapacity` enforces the negotiated
maximum, and a declared string length cannot force a large allocation, because
the cursor bounds the read against what remains. The Required Insert Count gap
recorded earlier is still the only known conformance defect in this file.

The TLS core is now read rather than scanned. Certificate verification matches
RFC 8446 section 4.4.3, restricts itself to two signature algorithms, and reports
failure rather than throwing — safe here only because nothing calls it. Handshake
framing bounds its uint24 length and cannot spin, since every message consumes at
least four bytes. Extension list decoding rejects trailing bytes and duplicate
extension types, which RFC 8446 section 4.2 requires. ClientHello and ServerHello
validate the legacy version, the null compression method and the cipher suite list
length. Certificate pinning checks the whole chain parses, requires 32-byte
fingerprints, refuses an empty pin set, and creates keys with
`kSecAttrIsPermanent: false`, which is what keeps the no-keychain-prompt invariant.
Application traffic secrets are gated on five explicit signals and the gate is
enforced rather than merely declared; a key update attempted before them closes the
connection with `keyUpdateError`, per RFC 9001.

One defect came out of it, recorded below. Nothing in the remainder uses a force
unwrap, `try!` or `fatalError`.

Both `WebTransportQUICCore` and `WebTransportTLSCore` are public products that
this repository's own client and server never use, because Network.framework
provides QUIC and TLS. Defects there are reachable by embedders, which is the
basis on which the one below was fixed rather than dismissed.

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

Both losses were confirmed mechanically rather than statistically: logging every
delivery showed the peer's later streams arriving while the first never did, and
a timed-out wait was shown to keep its claim by a deterministic test.

Rate figures were also recorded here — 16 / 300 before against 3 / 500 after —
and have since been **withdrawn**. Like every other rate on this page taken before
the mini runs, they came from the development machine and do not reproduce on a
host that is not busy. See "Measured again on hardware that was not busy".

**An inbound stream was sometimes delivered twice.** A QUIC stream identifier is
unique for the life of a connection and never reused, so the same identifier
arriving twice is a repeat of a stream already handed out. Network.framework does
this occasionally: the peer's CONNECT request stream is delivered, read, used to
establish the session, and then delivered again afterwards.

The repeat was believed to account for both failure shapes left open by 1.3.0.
Handed to the WebTransport stream path it was parsed as a new stream and rejected
as `unknown WebTransport stream marker: 0` — the marker being the HTTP/3 control
stream type read back off a stream the peer never framed that way. Handed instead
to a reader waiting for real work, it would block on a stream with nothing left to
give until the session timed out, which looked like a neat explanation for the
hangs.

Only the first of those survived measurement. The `marker: 0` shape has not
occurred once with the guard active; the hangs occur at the same rate with and
without it, and turned out to be load-induced. The second half of that reasoning
was a plausible story fitted to a defect that was genuinely there, which is a
tempting mistake to repeat.

The evidence was a straight correlation before anything was changed: across 300
instrumented sessions, 299 succeeded with no repeat and the single failure had
one.

The rate figures originally recorded here — 14 / 2100 before against 1 / 1400
after, all taken on the development machine — **did not reproduce and have been
withdrawn**. See "Measured again on hardware that was not busy" below for what
replaced them. They are named rather than deleted because they were quoted in a
release and someone will come looking for where they went.

### Measured again on hardware that was not busy

**The rate improvement did not survive controlled hardware, and the fix should
not be described as one.** Every measurement above was taken on the development
machine, which runs a game, a virtual machine and a driver process continuously.
Paired interleaving cancels load *within* a run, so those comparisons were
internally valid, but nothing cancelled whatever made that host's failure mix
unrepresentative.

Repeating the comparison on four otherwise unused Mac minis, using the published
release binaries:

| Host state | 1.3.0 | 1.3.1 |
| --- | --- | --- |
| Idle (load ~1.5 on 8 cores) | 0 / 4000 | 0 / 4000 |
| Every core saturated (load ~30) | 21 / 2400 | 28 / 2400 |

Neither release fails at all on an idle machine, and under load they are
indistinguishable. The reported drop from 15 / 2200 to 3 / 2200 does not
reproduce.

What does survive is narrower and mechanical: `marker: 0` occurred three times in
2100 unfixed sessions and once in an 800-session timing control, and has never
occurred with the guard active in roughly 6600 sessions. Acting on a stream
identifier the connection has already delivered is wrong regardless of how often
it bites, so the guard stays — as a correctness fix, not a reliability one.

The timing control is still worth recording, because the reasoning behind it was
right even though its conclusion was drawn on the wrong hardware: deduplication
adds work to the same delivery path that debug logging perturbs, so a build doing
identical bookkeeping without skipping the duplicate was measured alongside. On
the development machine it tracked the unfixed build (4 / 800 against 15 / 2200
and 3 / 2200). On controlled hardware there is no effect to attribute either way.

**Load is the variable that actually moves this.** Same minis, same binaries, CPU
hogs as the only change: zero failures idle, roughly 1% saturated. On the
development machine the same code measured 0.14%, 1.1% and 1.9% as its load
average rose through 14 and 18. Any future measurement of this failure has to
state the load it was taken under, or it means nothing.

**The duplicate delivery has not been reproduced outside this library** — a
separate matter from the stream *loss*, which has been, and which is described
above. A standalone harness opening the same shape of streams ran for roughly 700
loopback connections and 7000 across a four-machine LAN without a single repeat.
Those runs predate the discovery that load is the trigger and were made on idle
machines, so the negative result is weak on its own terms; it has simply not been
retried under load, because by then the loss had turned out to be the failure that
mattered. Deduplicating remains correct regardless of where the repeat originates:
acting twice on one stream identifier is wrong in any case.

The containerized matrix passes 5/5 across pywebtransport/aioquic, Quinn and
Quiche with the change in place. Deduplication cannot alter anything on the wire —
it declines to process a stream identifier already seen — but the accept path is
peer-facing, so the gate was run rather than reasoned about.

Two diagnostics established the shape before the cause was found, and both are
worth keeping in mind for similar work. Reordering the server's stream opening so
the QPACK streams went first took loopback failures from 4 / 400 to 0 / 400 —
proving the loss was positional rather than about the control stream, because
whichever stream went first was the one lost. And enabling the debug log made
failures vanish entirely (0 / 400), so every measurement of this defect had to be
taken with logging off.

**Tried and not kept: waiting for `ready` before the server sends.** The server
proceeds from `setup` rather than waiting for the connection to report `ready`,
so it opens its control stream and writes SETTINGS while the handshake is still
finishing. That looked like a sufficient explanation for the lost streams. A
three-way paired run — baseline, deduplication alone, deduplication plus the
wait — showed the wait adding nothing over deduplication alone, so it was
dropped. It is recorded here because the reasoning still looks right and someone
will think of it again; the measurement, not the reasoning, is the reason it is
not in the code.

## Still failing, and not yet explained

### Located: the peer's control stream is sent and never delivered

Both hung processes were captured under load and inspected from outside, and the
two task dumps together say what is happening.

The client is parked in `InteroperableQUICStreamQueue.next` beneath
`readPeerControlStream`, with its `inboundStreams` iterator armed and suspended in
`AsyncThrowingStream.Iterator.next`. The server is parked in `next` beneath
`acceptSession` closure #5 — which is the wait for the client's CONNECT request,
meaning it is already **past** opening its own control stream and writing SETTINGS
to it.

So the server sent its control stream, the client's handler was armed and waiting
for exactly that, and the stream was never delivered. Neither process is doing
anything: two threads, both idle, nothing scheduled. This is a lost delivery, not
slowness, which is also why raising the timeout does not help — see below.

It is the same positional first-stream loss recorded above. Attaching the handler
before `start()` in 1.3.0 reduced it and did not remove it.

**A longer deadline does not help.** Under identical load, 6 second and 60 second
timeouts failed at the same rate (3 / 500 against 8 / 500). A session that has not
completed in sixty seconds, when a healthy one completes in a tenth of a second,
is stuck rather than starved. That rules out the reading that these are merely
slow sessions on a busy machine.

**Settled: the loss is below this library.** A standalone harness — a
`NetworkListener<QUIC>` and a `NetworkConnection<QUIC>`, no HTTP/3 and no
WebTransport, handler attached before `start()`, server opening three
unidirectional streams — loses one of them on a saturated receiver:

| Host | Connections | Lost an inbound stream |
| --- | --- | --- |
| four saturated Mac minis | 1600 | 13 (0.81%) |

That is the same rate this implementation sees, and the earlier "does not
reproduce standalone" result was simply wrong: those runs were on idle machines,
taken before load was known to be the trigger. Two later corrections to the
harness mattered as well — its readiness bound was five seconds, which a saturated
host cannot meet and which discarded two thirds of the sample, and its collector
task held every connection alive because `inboundStreams` never returns, so each
iteration leaked a live connection and starved the ones after it.

Nothing is recoverable on an affected connection: the stream is not resent, which
is why a ten-fold longer deadline changes nothing. The runtime now reports
`peerControlStreamNotDelivered` instead of a bare timeout, so the condition names
itself and says the connection should be replaced rather than waited on. That is
a diagnosis, not a cure — the loss itself belongs to the transport, and is filed
with Apple as **FB24354509**, "Network.framework QUIC: an inbound stream is
silently never delivered to `inboundStreams` on a busy host", with the standalone
reproducer attached. Open at the time of writing, and reported with no similar
reports on record.

That closes this line of investigation as far as it can be closed here. What
remains open is not a question about this code.

### How to observe it, since this took a long time to find

Two things made it visible after it had resisted every other approach:

- **Sample from outside, after the hang.** Anything that adds work to the
  delivery path hides the failure — enabling the debug log takes it from about 1%
  to zero. An external `sample` or `swift-inspect` runs in another process after
  the session is already stuck, so it perturbs nothing.
- **Re-sign the binaries with `com.apple.security.get-task-allow`.** Without it
  `swift-inspect` cannot attach at all: `task_for_pid` fails with
  `(os/kern) failure 0x5`. The release binaries are ad-hoc signed and are not
  debuggable as shipped.

  ```sh
  codesign -f -s - --entitlements debuggable.entitlements WebTransportServer
  swift-inspect dump-concurrency <pid>
  ```

A thread sample alone is not enough and will mislead: a suspended Swift task has
no OS thread stack, so the process looks idle and empty. `dump-concurrency` is
what shows which `await` each task is sitting on.

### Remaining behaviour

Sessions still fail to establish and end in a timeout when the host is under
load — roughly 1% with every core saturated, and none observed at all on an idle
machine. Neither of the two fixes above changes that, and the duplicate-delivery
fix did not account for it as previously claimed here.

It is not yet worth guessing at. Guessing at a wire-level race is how the
datagram fix above ended up on the wrong call site. What is now known is where to
look: the failure is load-induced and disappears when any work is added to the
delivery path, which is the signature of a scheduling race rather than anything
on the wire.

**The acknowledgement tracker remembered every packet number forever.**
`QUICAckTracker` inserted each received packet number into a set and never removed
any, so the set grew for the life of the connection and `makeAckFrame` sorted the
whole of it on every call. The cost of acknowledging therefore rose with the age
of the connection rather than with what was being acknowledged. Tracking is now
bounded to a window, and the window doubles as the replay boundary: a number below
it is refused rather than forgotten, so evicting cannot let an old packet be
accepted twice.

The first attempt trimmed as soon as the set was one over the window, which
rebuilds it on every packet — the same cost profile the window exists to remove,
and it showed up immediately as a test that took seven seconds instead of twenty
milliseconds. Trimming is now deferred until the set is well past the window, so
it amortizes.

**The CRYPTO stream reassembler held whatever it was given.**
`TLSCryptoStreamReassembler` had no ceiling. CRYPTO frames carry an arbitrary
offset and are handled before the handshake authenticates anything, so a peer
could scatter single bytes across the offset space, never complete a message, and
make the receiver hold all of them — with each byte costing a dictionary entry
rather than a byte. RFC 9000 section 7.5 requires a limit and defines
CRYPTO_BUFFER_EXCEEDED for it. Bounded now, with retransmitted bytes not counting
against the ceiling so that an honest peer resending a lost frame is not refused
for repeating itself.

Two mechanical notes from doing this, both of which cost time and are already on
this page for a reason: adding a stored property to a public struct and rebuilding
incrementally segfaulted the test run, and the segfault then left the loopback
dirlock behind, which made the next run wait out a 180 second timeout. Both are
recorded under Method; both happened anyway.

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
