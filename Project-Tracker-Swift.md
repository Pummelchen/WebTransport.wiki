# Project Tracker — Swift

The work list for the **Swift package** of this repository. The portable C99 library has
[[its own tracker|Project-Tracker-C99]], and the repository-wide row and the conventions —
numbering, severity, where closed work is recorded — are on [[the tracker|Project-Tracker]].

This page lists **open work only**. A row that closes is deleted from the table; its number is
never reused and the row's text stays in this page's git history. Most of the Swift library's
history is not here at all: it lives in the GitHub issues, in the release notes published
with each release, and in the repository's git history.
This page holds what the tracker's numbering covers — the defects and open questions on the runtime
and wire path.

## Open work

| Ref | Status | Severity | Area | Item | Notes |
| --- | --- | --- | --- | --- | --- |
| WT-85 | open | P2 | swift, transport | A cleanly closed session leaves its QUIC connection to Network.framework: a started `NetworkConnection` cannot be cancelled — the Swift `Network` API exposes no `cancel()` — so both peers keep the connection until the peer closes it or QUIC's idle timeout expires. | Recorded while fixing the listener ceiling (`WT-84`). `maxConcurrentConnections` is counted by the runtime rather than handed to `NetworkListener.newConnectionLimit`, because that limit caps the listener's whole life rather than its concurrency. Not fixable inside this package: the missing API is Network.framework's. |
| WT-221 | open | P2 | swift, transport, tests | Sessions still fail to establish under load: the peer's HTTP/3 control stream is sent and never delivered, and both ends wait until they time out — roughly 1% of sessions with every core saturated, and none observed on an idle machine. | **Recorded from the Phase 05 review, which located it**: the client is parked in `InteroperableQUICStreamQueue.next` beneath `readPeerControlStream` and the server beneath `acceptSession`, with both processes idle, so it is a lost delivery rather than slowness. A longer deadline does not help (6 s and 60 s failed at the same rate: 3/500 against 8/500), and enabling the debug log suppresses it entirely, so it cannot be observed with instrumentation on the delivery path. The cause is below this package: Network.framework can drop an inbound QUIC stream on a saturated host. |
| WT-249 | open | P2 | swift, transport | **Suspected, unverified** (third-pass audit, `SWAUD-6`): CONNECT-stream capsules are read and written as raw stream bytes, while RFC 9114 §4.4 permits only DATA frames after CONNECT. | Third-pass audit report (`AUDIT/third-pass-swift.md`, since removed from the tree with the rest of the audit's working material and recoverable from the commit that added it, `383aa05`). No external peer was reachable to settle it, and the repository's recorded Swift 7/7 interop run and the C99 library both use the raw form, so the audit marked it suspected rather than a defect. Closing it needs an external peer or a deliberate, documented deviation; a code change on a guess would break the interop the evidence rests on. |

Nothing else on this page is open.
