# Project Tracker — Swift

The work list for the **Swift package** of this repository. The portable C99 library has
[[its own tracker|Project-Tracker-C99]], and the records that concern the repository as a whole —
the session handover, the pre-production audit and the release rounds — are on [[the tracker|Project-Tracker]].

Only **open** work is listed. A row that closes leaves the table and is recorded in the history
below; numbers are never reused, and the page's git history keeps every row as it stood. The
conventions (numbering, severity, what "closed" means) are on [[the tracker|Project-Tracker]].

Most of the Swift library's history is not here: it lives in the GitHub issues, in
`CHANGELOG.md`, and in the releases. This page holds what the tracker's numbering covers — the
defects and questions found on the runtime and wire path, and the rounds that closed them.

## Open work

| Ref | Status | Severity | Area | Item | Notes |
| --- | --- | --- | --- | --- | --- |
| WT-191 | open | P2 | swift, tests, ci | `pkcs12WithRSAIdentityStillResolvesAfterTheExceptionBoundary` fails on the development host with `OSStatus -26276`, deterministically and in isolation. | **New, found while verifying WT-185, and unrelated to it.** Proven pre-existing: the identical failure reproduces on a clean `0bb6c95` worktree with no working-tree changes, and both fixture checksums match `Resources/README.md` exactly, so the bundles are intact. `SecPKCS12Import` refuses a **LibreSSL 3.3.6**-generated RSA bundle on macOS 26.6.2 here while the CI `macos-26` runners accept it, and the same bundles are RC2-40-CBC, which a Homebrew OpenSSL 3.x also declines to read. Whether the difference is the macOS build or this host's Security state is not established. Consequence: on this host the Swift suite is **307 of 308** and **286 of 287** under TSan; every other test passes. |
| WT-197 | open | P2 | swift, transport, tests | A raw framework error still escapes through the inbound-stream and connection queues, so a bare `POSIXErrorCode` can still reach `listenerServesMoreSequentialSessionsThanTheDefaultCeiling`. | **New, found by CI on `df6d03d`** — the TSan job failed on that test with `POSIXErrorCode(rawValue: 57)` (ENOTCONN) *after* `WT-185` was closed, which is the useful part: it proves the fix was incomplete rather than wrong. `WT-185` named the error at `waitForReady`, and that path works. The remaining escapes are `InteroperableQUICConnectionQueue.dequeue` and `InteroperableQUICInboundStreamCollector.next`, which `throw failure` with whatever the framework handed them. The adversarial audit of `WT-185` predicted exactly this and the commit documented it rather than closing it; CI has now shown it is not only theoretical. The fix is to translate at those two boundaries as well — the open design question is that both are used *after* establishment too, so `connectionEstablishmentFailed` would mislabel a mid-session failure, which is why this is a row and not a one-line change. |
| WT-221 | open | P2 | swift, transport, tests | Sessions still fail to establish under load: the peer's HTTP/3 control stream is sent and never delivered, and both ends wait until they time out — roughly 1% of sessions with every core saturated, and none observed on an idle machine. | **Recorded from the Phase 05 review, which located it**: the client is parked in `InteroperableQUICStreamQueue.next` beneath `readPeerControlStream` and the server beneath `acceptSession`, with both processes idle, so it is a lost delivery rather than slowness. A longer deadline does not help (6 s and 60 s failed at the same rate: 3/500 against 8/500), and enabling the debug log suppresses it entirely, so it cannot be observed with instrumentation on the delivery path. The cause is below this package: Network.framework can drop an inbound QUIC stream on a saturated host. |
| WT-85 | open | P2 | swift, transport | A cleanly closed session leaves its QUIC connection to Network.framework: a started `NetworkConnection` cannot be cancelled — the Swift `Network` API exposes no `cancel()` — so both peers keep the connection until the peer closes it or QUIC's idle timeout expires. | Recorded while fixing the listener ceiling (`WT-84`). `maxConcurrentConnections` is counted by the runtime rather than handed to `NetworkListener.newConnectionLimit`, because that limit caps the listener's whole life rather than its concurrency. |
| WT-249 | open | P2 | swift, transport | **Suspected, unverified** (audit `SWAUD-6`): CONNECT-stream capsules are read and written as raw stream bytes, while RFC 9114 §4.4 permits only DATA frames after CONNECT. | Third-pass audit, `AUDIT/third-pass-swift.md`. No external peer was reachable to settle it, and the repository's recorded 7/7 interop evidence and the C99 library both use the raw form, so the audit marked it suspected rather than a defect. Closing it needs an external peer or a deliberate, documented deviation; a code change on a guess would break the interop the evidence rests on. |

Nothing else on this page is open. The closed rows that used to be listed here — `WT-1`, `WT-2`,
`WT-185`, `WT-186`, `WT-192` and `WT-222` — are recorded in the history below and recoverable from this
page's git history.

## History

## Addendum: the listener's connection ceiling is a concurrency cap (WT-84)

**WT-84** (P1, swift, runtime) -- **CLOSED** on `main` at `d94f9f8` and **released as 1.3.7**
from commit `3df28f2` (issue #23): a listener stopped accepting for the rest of its life once it
had served `maxConcurrentConnections` sessions in total.

The runtime passed the policy's ceiling to `NetworkListener.newConnectionLimit`. Measured
on macOS 26.6.2 with a minimal listener, that limit is a budget for the listener's whole
life and not a concurrency cap: a listener built with a limit of 2 hands exactly two
connections to its handler and never a third, even after both have ended and been
cancelled, and an ended connection does not return its slot. The default ceiling of 16 is
low enough to reach in normal operation — a desktop app that reconnects on each launch
reaches it in a handful of runs — and the failure was silent: the process stayed healthy,
every other transport it served kept working, and only new WebTransport sessions timed
out. The issue was reported after that symptom was chased as a client-side problem; with
the ceiling raised to 4096 the same loop got 90/90, which is what identified the limit as
a lifetime budget.

The fix: the listener runs without a framework limit and the runtime counts in-flight
connections itself (`InteroperableQUICConnectionBudget`). A connection is admitted only
while fewer than the ceiling are being served, and its slot is returned exactly once —
when the session is closed, when the peer closes it, when a session is released without
being closed, or when an accept fails — through a one-shot lease
(`InteroperableQUICConnectionLease`). Connections over the ceiling are still refused before
their handshake is driven, which is unchanged in effect from before.

Recorded alongside it, because it constrains any future teardown work: **a started
`NetworkConnection` cannot be cancelled.** The Swift `Network` API exposes no `cancel()`
on `NetworkConnection` (it does on the legacy `NWConnection`), and the new API ties a
connection's life to its `NetworkListener.run` handler instead. This runtime takes the
connection out of that handler after `start()`, which is what lets a session outlive the
accept, so the framework keeps the QUIC connection until the peer closes it or it idles
out. That is why the framework slot is not something this code can give back explicitly,
and why `maxConcurrentConnections` is now the runtime's own accounting rather than the
framework's. `WT-85` records the consequence that remains open.

**WT-85** (P3, swift, runtime): a session that ends cleanly leaves its QUIC connection to
the framework instead of closing it, so both peers keep a connection until the peer closes
it or QUIC's idle timeout expires. Nothing in the runtime can cancel it (`WT-84`), and the
WebTransport session close it does send — `CLOSE_WEBTRANSPORT_SESSION` plus a FIN on the
CONNECT stream — is a session-level ending that the transport does not treat as a reason
to stop. The observable cost is bounded resource use, not incorrect behaviour, and the
listener no longer depends on those connections ending. Exit criterion: either a supported
way to end the underlying connection promptly is found and used in session teardown, or
the idle timeout the server advertises is measured and documented as the bound.

## Addendum: a stream ended before its first byte (WT-86)

**WT-86** (P2, swift, runtime) -- **FIXED** on `main` at `354480f` and **released as 1.3.8**: a peer that
ends an inbound stream before writing to it was reported as
`QUICCodecError.truncated(needed: 1, available: 0)`.

Issue #24 asked whether a client that connects and then waits can lose its session to an empty stream read.
Measured against the real framework on macOS 26.6.2, with a plain `NetworkListener<QUIC>` and a raw
`NetworkConnection<QUIC>` client: `receive(atMost:)` waits for a byte, because `atLeast` defaults to 1, and
a stream the peer opens without writing to is not even delivered to the inbound-stream handler until its
first byte arrives. The interleaving the report feared therefore does not exist, and the consumer's "speak
first" workaround can be deleted with its note corrected.

An empty read does happen in one case -- the peer FINs a stream with nothing on it -- and the runtime
discarded the `endOfStream` flag that says so, so the empty buffer reached the codecs and a peer protocol
violation was reported as an internal truncation. `InteroperableQUICHelpers.decideFirstChunk` now
classifies a chunk as bytes, a wait, or a peer ending; an empty chunk on a stream that has not ended is
waited out; and `WebTransportNetworkRuntimeError.peerClosedStreamWithoutData(streamID:)` is raised on the
four reads whose protocol requires data: the extended CONNECT request stream, an inbound WebTransport
stream, the peer's HTTP/3 control stream, and the CONNECT response. Three tests cover it, 300 package tests
pass, and the strict build, strict test run and formatting lint are clean.

## Addendum: WebTransport Swift 1.3.8 is published, with a green run of the tag (WT-101)

**WT-101** (P2, swift, release, ci) -- **CLOSED** on `main`; the release is public at
[releases/tag/1.3.8](https://github.com/Pummelchen/WebTransport/releases/tag/1.3.8). The tag alone was not the
release; these were the publish-and-confirm steps, and all four are done.

Done on the tagged commit `13d29fd` (13 September 2026): the changelog and README carry 1.3.8, both package
entry points build with the CI job's own flags (`-warnings-as-errors -strict-concurrency=complete
-require-explicit-sendable`), `swift test` passes **300 tests** (up from 297: the three regression tests for the
issue #24 fix), `Swift/check-api-compatibility.sh` is clean, and `Swift/build-release-apple-silicon.sh` produced
reproducible artifacts across two independent clean arm64 builds.

Then the four steps this addendum was written to track:

1. **The CI run is green, and it is a run of the tagged revision.**
   [Run 34755613646](https://github.com/Pummelchen/WebTransport/actions/runs/34755613646) was dispatched on the
   tag because the push-triggered run for `13d29fd`
   ([34734361916](https://github.com/Pummelchen/WebTransport/actions/runs/34734361916)) was **cancelled by the
   workflow's own concurrency group** when later commits reached `main` -- not starved by a runner backlog, which
   is what this row said before the run was read. All three jobs pass: macOS 26 / Swift 6.3.3, the peer-input fuzz
   job under ASan and the in-process suite under TSan. The run is green on a second attempt; the first failed
   `listenerServesMoreSequentialSessionsThanTheDefaultCeiling` with a runner-side `Network is down` (ENETDOWN),
   which is `WT-185`.
2. **The assets are uploaded** -- `WebTransportClient`, `WebTransportServer` and `SHA256SUMS` -- built from a
   worktree at the tag rather than from `main`, so the binaries match the tagged source even though later commits
   had landed. Published sums: `WebTransportClient f6de934c…`, `WebTransportServer fdd026fa…`. They differ from
   the `9b2c2848…`/`d8abe2c3…` this row recorded earlier because a raw Mach-O hash carries the linker's UUID;
   only the *normalized* hash (UUID zeroed) is stable across builds, which is what the script compares and what
   makes the reproducibility claim the right shape.
3. **The published assets are verified.** Downloaded back from the release, `shasum -a 256 -c SHA256SUMS` passes
   for both, and both 40-scenario conformance suites were run against the downloads from the tagged checkout:
   `passed=40 failed=0 total=40` each. That check found a real gap -- `release-products` and
   `release-script-stale-spikes` read `Package.swift` and `Swift/build-release-apple-silicon.sh` from the working
   directory, so from a directory holding only the assets the suite reports `passed=38 failed=2`, and the README's
   own download-and-run instructions therefore reported two failures. The README now says to `chmod +x` (a release
   upload does not carry the mode) and which two scenarios need a checkout; making them report "not in a
   checkout" rather than fail is `WT-186`.
4. **The interop boundary is stated.** The release page says the containerized five-implementation matrix was last
   run against **1.3.5** and was not rerun for 1.3.8, which changes no wire encoding, rather than implying that
   interop evidence is per-release.

## Addendum: the 1.3.8 release round and the four things its verification turned up (WT-101, WT-184, WT-185, WT-186, WT-187)

`WT-101` (above) closed the 1.3.8 release, and running the release checks rather than trusting them found four
things worth their numbers. Two are fixed here, two are filed.

**WT-184** (P3, c99, tests, process) -- **CLOSED** at `785b384`. The Clang Static Analyzer gate added in `WT-176`
is clean on macOS and was **red on both Linux legs** of `c99-ci.yml`: seven `core.NonNullParamChecker` findings
-- "null pointer passed to 2nd parameter expecting 'nonnull'" -- at `src/http3/qpack.c:37,38,56`,
`src/http3/qpack_dynamic.c:83,84`, `src/quic/protection.c:404` and `src/tls/handshake.c:705`. The difference is
the C library and not the code: only glibc declares `memcpy` and `memcmp`'s pointer parameters nonnull, so the
Linux analyzer sees an attribute the macOS one has no reason to model. All seven are a NULL with a **zero**
length -- an input each of those entry points checks for and accepts -- handed to a call that is a no-op at that
length. Each call is now guarded by the length the pointer is used with, which is the idiom the tree's other
copies already used (`core/buffer.c`, `connection_id.c`, `datagram.c`); no behaviour changes, because
a zero-length comparison is equal and a zero-length copy moves nothing. The four paths had **no test**, which is
why nothing else had caught it, so fourteen checks were added: an empty dynamic-table entry with a NULL name and
value, NULL name and value lookups in the static table, a Retry with neither an ODCID nor a payload, and the
empty certificate chain RFC 8446 section 4.4.2 defines. Reproduced before and after in a Debian container
(`clang 19.1.7`): the pre-fix worktree reports exactly those seven findings over 93 sources, the fixed tree
reports none, and macOS is unchanged. 83 programs, 91,326 checks, green in the debug, release and sanitizer trees.

**WT-187** (P3, c99, build, ci) -- **CLOSED** at `cd30a12`. Closing WT-184 let the Linux job past the analyzer for
the first time in this series, and the next step failed: **the Windows platform branch had never actually been
compiled on Linux**. `check-windows-platform.sh` looked for OpenSSL headers in Homebrew's prefixes and then in
`/usr/include`, and a runner with `libssl-dev` installed matched the last one -- so the mingw cross-compile was
handed `-I /usr/include`. Include paths are searched before the target's own system directories, so
`#include <stdint.h>` resolved to the host's glibc header and then wanted `bits/libc-header-start.h`, which a
Windows target does not have. It would have failed this way the first time it ran; the analyzer's red upstream is
why it had not. Fixed in the two places the problem lives: the CI job now unpacks the pinned Windows OpenSSL
**before** the compile step as well as before the link step, so the compile check uses the target's own headers,
and the script's host fallback searches with `-idirafter` instead of `-I` -- appending the directory after every
target directory, so only OpenSSL's headers come from the host and the standard ones stay the target's. Debian
and Ubuntu split those headers across `/usr/include` and the multiarch directory, so both are appended. The
script prints which headers it used, because "compiled against a host OpenSSL" and "against a Windows one" are
different claims and only the output can tell them apart. Verified in an `ubuntu:24.04` container: with the
target headers, 75 library sources and 104 test and app sources compile and the link step produces 89 PE32+
executables and one shared library; without them, the host fallback compiles the same 75 and 104. The run that
closes it, [C99 CI 34756470787](https://github.com/Pummelchen/WebTransport/actions/runs/34756470787), is the
**first fully green C99 CI in this series**: all three legs -- ubuntu-24.04 with clang, ubuntu-24.04 with gcc and
macos-26 with clang -- pass the build, the unit tests, the RFC vectors, the release tree, the package consumer,
the compliance matrix, the portability inventory, the analyzer, cppcheck and both Windows steps, with the
sanitizer tree on the two clang legs. The Swift job for the same commit is green too.

**WT-185** (P3, swift, ci, tests) -- **NEW, filed**. `listenerServesMoreSequentialSessionsThanTheDefaultCeiling`
failed the first CI attempt of the 1.3.8 tag with `POSIXErrorCode(rawValue: 50): Network is down` (ENETDOWN)
after 16.7 seconds, then passed on rerun and has passed on every local run. ENETDOWN is the runner's network
stack rather than anything the library asks of it, and this is the longest network loop in the suite -- 20
sequential sessions against the default ceiling of 16 -- running in parallel with everything else. Recorded
because a test that fails for a reason the library cannot reproduce is exactly the suspicion this page exists to
keep. If it recurs, the shape to look at is whether the loop's listeners are torn down faster than the runner
tolerates, and a second recurrence is the case for making it serial or retrying it on that specific errno.

**WT-186** (P3, swift, tools, docs) -- **NEW, filed, documentation half closed** at `52d7449`. The published
binaries' `--scenario all` cannot pass outside a checkout, and the README's own download-and-run instructions
ended in that failure. `release-products` reads `Package.swift` and `release-script-stale-spikes` reads
`Swift/build-release-apple-silicon.sh`, both from the current working directory, so from a directory holding only
the two assets the suite reports `passed=38 failed=2` -- a missing file rather than a skip. The same pass found
that a release upload does not carry a file's executable mode, so the downloaded binaries were not runnable at
all until `chmod +x`. The documentation half is closed: the README and the release page now say to `chmod +x`,
name the two scenarios that need a checkout, and give the `passed=38 failed=2` shape so a reader recognises it
instead of reading it as a broken binary, and `Known-Limitations` records it. The code half is the skip notion
the runner lacks: a scenario should be able to declare that it needs the repository, the summary should count it
as skipped with its reason, and the suite should not say "failed" for a scenario it could not attempt -- the
shape the C99 checks already use for a missing tool. It touches the suite's output contract, which several Swift
tests assert.

## Addendum: the two self-contained rows are closed, and a host failure is recorded (WT-185, WT-186, WT-191)

This is the next session, on a different machine (`/Users/node3/Downloads/WebTransport`, macOS 26.6.2, Xcode 26.6,
Swift 6.3.3). It took the two rows the handover put first, because they are the two that need no infrastructure.

**`WT-185` CLOSED at `b1b48bb`.** The handover recorded one errno and two occurrences. The CI logs hold **two
errnos and three occurrences**, and the row is corrected in place rather than quietly:

| Run | Job | Error | Duration |
| --- | --- | --- | --- |
| `34755613646` attempt 1 (tag `13d29fd`) | macOS 26 / SwiftPM | `POSIXErrorCode(rawValue: 50)` ENETDOWN | 16.740 s |
| `34755388133` (`4190fbc`) | Thread Sanitizer | `POSIXErrorCode(rawValue: 57)` **ENOTCONN** | 7.233 s |
| `34757623858` attempt 1 (`0bb6c95`) | Thread Sanitizer | `POSIXErrorCode(rawValue: 50)` ENETDOWN | 8.706 s |

Three consequences followed from that table. It is not a TSan-only condition — the tag's failure was in the
**plain macOS job**. It is not one errno, so a fix that special-cased `ENETDOWN` would have missed `ENOTCONN`.
And it is not primarily a test problem: **`waitForReady` rethrew `NetworkConnection.State.failed(error)`
verbatim**, so a transient local-stack condition reached `connectSession` and `acceptSession` callers as a bare
`POSIXErrorCode`, with nothing to distinguish "try again" from "that address is wrong". That is the defect the
row was groping for, and it is in the library rather than the test.

The fix names the condition (`connectionEstablishmentFailed(role:domain:code:)`, keeping the framework's domain
and code whole) and adds `isTransientEstablishmentFailure` over a *class* of POSIX codes. The test then retries
only that named case, bounded, and a new test pins that `timeout` is **not** retryable — because issue #23, the
defect that file exists to catch, presents as a timeout, so the retry cannot swallow it.

**Not reproduced locally, and that is stated rather than glossed.** Forty runs of the test under Thread Sanitizer
with four CPU load loops produced zero failures. The fix rests on the code path plus the CI error shape, not on a
reproduction, because the only way a bare `POSIXErrorCode` reaches that test is the two raw rethrows that were
found.

**One design correction worth recording**, found by reading the connection queue rather than by a failing test:
the first version opened a **fresh accept per attempt** and cancelled the previous one.
`InteroperableQUICConnectionQueue` removes a cancelled waiter asynchronously
(`withTaskCancellationHandler` → `Task { removeWaiter(id) }`), and `releaseIfAbandoned` *releases* a connection
that wins that race rather than serving it — so a retry could lose the very connection it was waiting for. One
accept waiter now serves the whole round.

**The audit caught the fix being inert, and that is the most important thing on this page.** An independent
adversarial review asked whether a real `NWError` bridges to `NSPOSIXErrorDomain`. It does not:
`NWError.posix(.ENETDOWN)` bridges to `NSError` under the domain **`"Network.NWError"`**, so a predicate reading
the bridged domain would never match a real failure. The retry would have done nothing, the CI flake would have
returned exactly as it was, and the suite would have stayed green while saying otherwise — the worst shape a fix
can take. The translation now unwraps the `NWError` case and reports the condition under the POSIX domain it
actually is, and `posixNetworkErrorsAreNormalisedFromTheFrameworkError` pins the bridging, with the measurement
itself as its first assertion so a change in the framework's bridging fails a test instead of silently disarming
the fix.

**`WT-192`**, found by that same question and closed with it: `isTransientNotConnected` had the identical flaw, so
the `ENOTCONN` retry in `openBidirectionalStream` was dead code — the predicate was false for every error the
runtime actually receives. The two are one misunderstanding repeated, which is why they closed together rather
than one function apart.

The audit also found four smaller things, all corrected rather than argued with: the accept waiter's budget did
not cover the retry window, so a late transient could still fail a round the retry had recovered from; the skip
heuristic accepted any `Package.swift` as evidence of *this* checkout, so it now requires a marker only this
package declares; `WebTransportErrorSurface.publicDescription` collapsed the new case into the generic line, so
the named conditions now reach the sanitized public surface without their identifiers; and three comments
overclaimed — C99's report was said to use the same tokens (it uses `passed`/`failed`/`unsupported` where Swift
prints `PASS`/`FAIL`/`SKIP`), the translation was said to keep raw framework errors out of the public API
entirely (other paths still surface them), and the establishment description said the endpoint was never reached
although the server role is reached. None of those was load-bearing, and all of them were claims the code did not
support — which is the category this page exists to keep short.

**`WT-186` CLOSED at `22d4ec2`** (the code half; the documentation half was already closed at `52d7449`). A result
is three states rather than a boolean; a scenario declares the repository files it reads and is skipped with its
reason when none is present; the summary reports `passed/failed/skipped`; `--json` gains a top-level `skipped` and
a per-scenario `status`; and `--help` documents the exit statuses. The exit status follows the C99 report:
**1** when anything failed, **3** when nothing failed but something was not attempted, else 0. Verified on the
built binaries — `passed=40 failed=0 skipped=0 total=40` exit 0 inside a checkout, `passed=38 failed=0 skipped=2
total=40` exit 3 outside one — and inside a checkout nothing changes.

**`WT-191` FILED, and it is why the local suite is not fully green.**
`pkcs12WithRSAIdentityStillResolvesAfterTheExceptionBoundary` was seen failing while `WT-185` was verified. It is
**not** a flake and **not** caused by this work: it fails deterministically in isolation, reproduces identically
on a clean `0bb6c95` worktree, and both fixture checksums match `Resources/README.md`. `SecPKCS12Import` returns
`OSStatus -26276` for a LibreSSL 3.3.6 RSA bundle on this host while CI accepts it. Every other test passes:
**307 of 308**, and **286 of 287** under TSan. Recorded rather than fixed, because the cause is not established
and the row is host-specific.

**Environment facts for the next session.** This host reaches the repository at
`/Users/node3/Downloads/WebTransport` and the wiki at `/Users/node3/Downloads/_wt-wiki`, and the C99 tree is
untouched by this work (0 changed files under `C99/`). The three other LAN nodes answer as `nodeN@nodeN`
(8 cores, 8 GB, macOS 26.6.2) with node2 holding VMware Fusion, and the Intel VPS `deltasona` — Debian 13 trixie,
x86_64, 8 cores, 15 GB, Docker 26.1.5 — is reachable by key. That matters because the handover called the two
remaining Definition-of-Done criteria infrastructure-bound: the VPS is the **Debian** host the plan names, and
node2 is a candidate Windows runner. Neither was used in this session, which stayed inside the two self-contained
rows by decision.

## Phase 05 — the line-by-line protocol review of the Swift core

*Moved here from the wiki page `Audit-Phase-05`, which this section replaces: the review is the Swift
library's work, and its two open items (`WT-221`, `WT-222`) are rows in the table above.*

Working record of the line-by-line read of the protocol core against
`draft-ietf-webtrans-http3-16`, RFC 9114, RFC 9204 and RFC 9000. Phase 05 exists
because fuzzing, sanitizers and the conformance suite prove different things:
they show that no input crashes a parser and that the implementation agrees with
itself. Only reading against the specification shows whether that agreement is
correct.

### Method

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

### Progress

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

### Confirmed and fixed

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

#### Measured again on hardware that was not busy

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

### Still failing, and not yet explained

#### Located: the peer's control stream is sent and never delivered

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

#### How to observe it, since this took a long time to find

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

#### Remaining behaviour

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

### Checked and dismissed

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

### Observations, not defects

- `writableSession` permits opening new streams while a session is `draining`.
  The draft says a peer "SHOULD avoid" this, so it is lenient rather than wrong.
- `WebTransportSessionManager` is public and large. Several defects above were
  reachable only through it and not through the shipped runtime, which is worth
  remembering when judging severity: the blast radius is embedders, not this
  repository's own server.

## Addendum: the third audit pass — Phase F (September 2026)

The repository's **third audit pass** ran over the same tree, after 1.4.0 shipped, with two independent
read-only agents — one on the Swift package, one on the C99 library. Its index is `AUDIT/phaseF.md` in the
repository, and the two reports are committed verbatim beside it:
[`AUDIT/third-pass-swift.md`](https://github.com/Pummelchen/WebTransport/blob/main/AUDIT/third-pass-swift.md)
(135 lines, findings `SWAUD-1`…`SWAUD-7`) and
[`AUDIT/third-pass-c99.md`](https://github.com/Pummelchen/WebTransport/blob/main/AUDIT/third-pass-c99.md)
(399 lines, findings `CAUD-1`…`CAUD-16`).

**On this page, the pass closed two rows and filed one:**

- **`WT-1` CLOSED at `5818448`** — the Retry Integrity Tag is now computed and verified (RFC 9001 §5.8), with
  the original Destination Connection ID carried on the packet type and on the decode signature, and
  verification going through `AES.GCM.open` so the comparison is the platform's constant-time authentication.
  The row had waited on exactly that API decision.
- **`WT-222` CLOSED** — the line-by-line review of `WebTransportInteroperableNetworkRuntime.swift` is finished:
  all 3381 lines were read, which is what produced `WT-244`…`WT-248`, `WT-249` and `WT-250`.
- **`WT-249` FILED (open, `SWAUD-6`, suspected/unverified)** — CONNECT-stream capsules are sent as raw stream
  bytes while RFC 9114 §4.4 permits only DATA frames after CONNECT. It stays open because no external peer was
  reachable, and the repository's recorded 7/7 interop evidence and the C99 library both use the raw form;
  closing it needs an external peer or a deliberate documented deviation.

The rest of the pass's Swift findings are fixed and committed at `5818448` (`WT-227` Swift half, `WT-228`,
`WT-250`) and `a31b0dc` (`WT-244`, `WT-245`, `WT-246`, `WT-247`, `WT-248`), each reproduced against a real
loopback QUIC session by a test that failed first. Verification, run by the lead auditor: **369 tests in 7
bundles, 0 failures** under `-warnings-as-errors -strict-concurrency=complete -require-explicit-sendable`, plus
`--sanitize=address` exit 0 and `--sanitize=thread --skip CLIProcess --skip ReleaseArtifacts` exit 0; Swift CI
on `a31b0dc` was green.

**Open on this page now: 5 rows** — `WT-85`, `WT-191`, `WT-197`, `WT-221` and the new `WT-249`. All five were
already open before this pass. `WT-191` and `WT-197` remain **UNFIXED**: the third pass did not address either
and makes no claim otherwise.
