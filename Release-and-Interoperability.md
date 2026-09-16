# Release and Interoperability

Release claims are tied to a tagged source revision, CI run, reproducible artifacts, and dated interoperability evidence.

## Current release

[WebTransport Swift 1.3.8](https://github.com/Pummelchen/WebTransport/releases/tag/1.3.8) was published on 13 September 2026 from the tag `1.3.8`, on commit `13d29fd`. The code audit for the 1.3 series was performed by Claude Opus 5.

**CI status, stated exactly.** The tagged revision is **green**:
[Swift CI run 34755613646](https://github.com/Pummelchen/WebTransport/actions/runs/34755613646), dispatched on the
tag itself, passes the macOS 26 package job, the peer-input fuzz job under AddressSanitizer and the in-process
suite under Thread Sanitizer. It went green on a second attempt: the first failed
`listenerServesMoreSequentialSessionsThanTheDefaultCeiling` with a `Network is down` (ENETDOWN) from the runner,
which reproduced neither on this machine nor on rerun and is filed as `WT-185`. The earlier push-triggered run for
`13d29fd`, [34734361916](https://github.com/Pummelchen/WebTransport/actions/runs/34734361916), was **cancelled by
the workflow's own concurrency group** when later commits reached `main` -- it never ran, which is why the tag was
dispatched by hand rather than cited.

| Artifact | Platform | SHA-256 |
| --- | --- | --- |
| `WebTransportClient` | macOS arm64 | `f6de934c1a854569709523c8451fa359d320e8e2ff40461574d82b680e2138dd` |
| `WebTransportServer` | macOS arm64 | `fdd026fae9542c426cb4aacd78b9af850b6ad24ae721cdac3f90df675a08b7f7` |
| `SHA256SUMS` | Checksum manifest | Published with the release; `shasum -a 256 -c SHA256SUMS` verifies both binaries |

Those sums are the published assets' own: the three files were downloaded back from the release after publication
and verified against its `SHA256SUMS`, and both 40-scenario conformance suites were then run against those
downloads from the tagged checkout -- `passed=40 failed=0 total=40` for each. From a directory that holds only the
assets the suites report `passed=38 failed=2`, because two scenarios read `Package.swift` and
`Swift/build-release-apple-silicon.sh` from the working directory to assert source-tree properties (`WT-186`).

> **Corrected after the release.** The `passed=38 failed=2` figure above is what the 1.3.8 binaries printed, and it
> is kept as the record of what was verified at that tag. From `main` at `787f26c` those two scenarios are instead
> reported as **skipped with their reason**, so the run reads `passed=38 failed=0 skipped=2` and exits **3** —
> nothing failed, something was not attempted. An incomplete run is no longer spelled the same way as a broken
> one. See [[Implementation Status|Implementation-Status]] and [[Known Limitations|Known-Limitations]].
`./Swift/build-release-apple-silicon.sh` reproduces the artifacts: it builds both products twice from a clean tree
and compares normalized Mach-O hashes (the linker's UUID zeroed, since it differs per link and carries nothing),
so the published sums can be rebuilt from source.

Both binaries are thin arm64 Mach-O and run natively on every Apple Silicon Mac,
M1 and later. They are ad-hoc signed rather than Developer ID signed and are not
notarized, so Gatekeeper quarantines them on first run; a release upload does not carry a
file's executable bit, so `chmod +x` before clearing the attribute with `xattr -d
com.apple.quarantine`. No Intel or universal binary is published.

### Interoperability evidence for this release

The containerized five-implementation matrix was last run against **1.3.5**; it has not been rerun for 1.3.8.
1.3.8 changes no wire encoding, so the 1.3.5 evidence stands for the encoding, and the remote matrix of
16 August 2026 (7/7 across five implementations) remains the standing interop claim. The release page states the
same revision boundary rather than implying per-release interoperability evidence.

### Previous releases

[1.3.7](https://github.com/Pummelchen/WebTransport/releases/tag/1.3.7) was published from commit `3df28f2` on 13 September 2026, with CI green across all three jobs, and artifact sums `6c2075ec…` and `cfd88a45…`.

[1.3.6](https://github.com/Pummelchen/WebTransport/releases/tag/1.3.6) was published from commit `1643ed4` on 12 September 2026, with artifact sums `fa07a2a1…` and `956b08f7…`.

[1.3.5](https://github.com/Pummelchen/WebTransport/releases/tag/1.3.5) was published from commit `b1c5625` on 16 August 2026, with artifact sums `90ceef67…` and `78c09f21…`.
[1.3.4](https://github.com/Pummelchen/WebTransport/releases/tag/1.3.4) was published from commit `a777b26` on 16 August 2026, with artifact sums `5aab556c…` and `2c617c4a…`.
[1.3.3](https://github.com/Pummelchen/WebTransport/releases/tag/1.3.3) was published from commit `56a521e` on 16 August 2026, with artifact sums `e189a3a2…` and `f0923502…`.
[1.3.1](https://github.com/Pummelchen/WebTransport/releases/tag/1.3.1) was published from commit `ac1c71c` on 15 August 2026, with artifact sums `d74e99f6…` and `1113bd10…`.
[1.3.0](https://github.com/Pummelchen/WebTransport/releases/tag/1.3.0) was published from commit `3060a6e` on 15 August 2026, with artifact sums `f975de2c…` and `3dc8d2ca…`.
[1.2.0](https://github.com/Pummelchen/WebTransport/releases/tag/1.2.0) was published from commit `d433de1` on 11 August 2026, with artifact sums `9cbbbdb5…` and `0c22aec9…`.

### What 1.3.8 changed

A defect-fix release for issue #24. No wire-format changes, and nothing added to or removed
from the public API.

The runtime read the first chunk of a stream and dropped the `endOfStream` flag, so a peer
that FINed an inbound stream without writing to it produced
`QUICCodecError.truncated(needed: 1, available: 0)` -- a message that reads like an internal
truncation rather than a peer that is not following the protocol. The framework's own
behaviour was measured first: `receive(atMost:)` waits for a byte, and a stream the peer
opens without writing to is not delivered to the inbound handler until its first byte
arrives, so the interleaving the issue feared does not exist. An empty read does happen in
exactly one case -- the peer FINs a stream with nothing on it -- and that case now raises
`WebTransportNetworkRuntimeError.peerClosedStreamWithoutData(streamID:)` on the four reads
whose protocol requires data, the request stream, an inbound WebTransport stream, the peer's
HTTP/3 control stream and the CONNECT response. A read that returns no bytes while the
stream is still open is waited out, so "nothing yet" and "the peer is done" cannot be
confused. Three regression tests cover it, which is why the suite count moves from 297 to
300.

### What 1.3.7 changed

A defect-fix release for issue #23. No wire-format changes, and nothing added to or
removed from the public API.

`maxConcurrentConnections` was passed to Network.framework's `newConnectionLimit`,
which on macOS 26 caps the listener's whole life rather than its concurrency: measured
with a minimal listener, a limit of 2 hands exactly two connections to its handler and
never a third, however long ago the first two ended, and a connection that ends never
returns its slot. A server therefore stopped accepting permanently once it had served
that many sessions in total — silently, with the process healthy, every other transport
it served still working, and each new WebTransport session timing out. The runtime now
counts in-flight connections itself and returns each slot exactly once, when a session
is closed, when the peer closes it, when a session is released without being closed, or
when an accept fails; a connection over the ceiling is still refused before its
handshake is driven.

Two regression tests cover the defect and its bound: five sequential sessions against a
ceiling of 2, the reported shape of the default ceiling of 16 with twenty sequential
sessions, and a connection arriving while the ceiling is held by a live session, which
must still be refused. The package test count rose from 294 at 1.3.6 to 297.

Recorded as `WT-85` while fixing it: a started `NetworkConnection` cannot be cancelled,
because the Swift `Network` API exposes no `cancel()` for it and ties a connection's
life to its `NetworkListener.run` handler. A cleanly closed session therefore leaves
its QUIC connection to the framework until the peer closes it or it idles out, which is tracked as `WT-85` on the [[Swift tracker|Project-Tracker-Swift]].

### What 1.3.6 changed

A defect-fix release from a further audit of the codecs, the runtime and the
command-line tools. No wire-format changes, and nothing removed from the public API.

The widest-reaching fix is the accept queue. A timed-out accept used to leave its
waiter at the head of the connection queue, so the next accepted connection was
handed to the abandoned waiter and dropped — and under the documented accept loop,
whose default timeout is one second, every client arriving slower than that was lost.
Shutdown now wakes parked accepts, closing the loop that created those waiters.

The rest are conformance and robustness fixes: `NEW_CONNECTION_ID` length and
long-header validity, the HKDF-Expand output ceiling, transport-parameter value
validation, the `retire_prior_to` watermark, DATAGRAM and PING retransmission
classification, the CRYPTO reassembly ceiling, an explicit concurrency limit being
ignored when a policy was supplied, and silent datagram truncation. A PKCS#12
identity whose certificate carries explicit curve parameters now throws a catchable
error instead of terminating the process.

The package test count rose from 280 at 1.3.5 to 294.

### What 1.3.5 changed

No behaviour. It is the release the full remote matrix stands behind: seven proofs
across five implementations, with platform system trust over a routable path. The
tree is also formatted and the formatter is a blocking gate.

### What 1.3.4 changed

Brings the QPACK Required Insert Count onto the encoding RFC 9204 section 4.5.1.1
specifies, removing the one place this implementation was known to disagree with a
conforming peer on the wire, and bounds the CRYPTO stream reassembly buffer. The
first is a wire change, so the containerized matrix was run rather than reasoned
about: 5/5.

### What 1.3.3 changed

Little code, and one substantial conclusion: the session establishment failures
under load are a Network.framework defect rather than a weakness of this package.
An inbound QUIC stream can be dropped on a saturated receiver, and a standalone
harness with no HTTP/3 in it loses one of three peer-opened streams in 13 of 1600
connections. The runtime now reports `peerControlStreamNotDelivered` instead of a
bare timeout, and the acknowledgement tracker no longer grows for the life of a
connection. See [[Known Limitations|Known-Limitations]].

### What 1.3.1 changed

One fix: an inbound QUIC stream delivered twice by the transport was processed
twice. A QUIC connection never reuses a stream identifier, so acting on a repeat
is always wrong, and the `unknown WebTransport stream marker: 0` failure it caused
has not been seen since.

It is a correctness fix rather than a reliability improvement, and the release
notes originally overstated it. Measured afterwards on four idle Mac minis, 1.3.0
and 1.3.1 each completed 4000 loopback sessions without a failure, and under
saturating load both failed at roughly 1% with no difference between them. See
[[Known Limitations|Known-Limitations]].

### What 1.3.0 changed

Two fixes decided whether the implementation works with real peers at all: the
HTTP/3 critical-stream violations that made every browser refuse the connection,
and the inbound-stream delivery defects that made roughly one loopback session in
twenty hang until it timed out. It also adds server TLS identity injection,
graceful shutdown, admission limits and certificate expiry reporting, and refuses
the development certificate on non-loopback binds — the one change that is not
backwards compatible. Session establishment is still not fully reliable; see
[[Known Limitations|Known-Limitations]].

## Continuous integration

`.github/workflows/swift-ci.yml` runs on pull requests, pushes to `main`, and manual dispatch using GitHub's `macos-26` runner. It:

1. reports the Xcode and Swift toolchains;
2. verifies the two package manifests agree on every shared target;
3. lints formatting (blocking);
4. builds the root package;
5. emits symbol graphs and converts the DocC catalog;
6. builds a standalone public API consumer;
7. produces and verifies reproducible release artifacts;
8. runs the complete Swift test suite with artifact checks enabled;
9. runs all 40 client and 40 server conformance scenarios.

Two further jobs run in parallel:

- **Fuzz peer-facing parsers / ASan** — the peer-input corpus at a large budget under AddressSanitizer.
- **Thread Sanitizer** — the in-process suite, excluding the subprocess suites whose wall-clock timeouts the sanitizer's slowdown exceeds.

The [1.3.8 release-commit run](https://github.com/Pummelchen/WebTransport/actions/runs/34755613646) was **dispatched on the tag** and passed all three jobs: the macOS 26 / Swift 6.3.3 SwiftPM job with the strict diagnostics, 300 package tests and both conformance suites; the peer-input fuzz job under AddressSanitizer; and the in-process suite under Thread Sanitizer. It went green on a second attempt (the first failed the listener ceiling test with a runner-side ENETDOWN, `WT-185`), and the push-triggered run for the same commit was cancelled by the workflow's concurrency group rather than starved by a backlog. The [1.3.7 release-commit run](https://github.com/Pummelchen/WebTransport/actions/runs/34729389223) passed all three jobs: the macOS 26 / Swift 6.3.3 SwiftPM job with the strict diagnostics, 297 package tests and both conformance suites; the peer-input fuzz job under AddressSanitizer at 20,000 iterations; and the in-process suite under Thread Sanitizer. The [1.2.0 release-commit run](https://github.com/Pummelchen/WebTransport/actions/runs/31460537265) passed every step that existed at the time; the [1.3.0](https://github.com/Pummelchen/WebTransport/actions/runs/31843015206), [1.3.1](https://github.com/Pummelchen/WebTransport/actions/runs/31862980389), [1.3.3](https://github.com/Pummelchen/WebTransport/actions/runs/31915743088) [1.3.4](https://github.com/Pummelchen/WebTransport/actions/runs/31920129100) and [1.3.5](https://github.com/Pummelchen/WebTransport/actions/runs/31922765289) release-commit runs each passed all three jobs, as did the [1.3.6](https://github.com/Pummelchen/WebTransport/actions/runs/34661541458) run. Note that the build step compiles
with `-warnings-as-errors` while a plain local `swift build` does not, so a
warning is invisible locally and fails the build here. Reproduce CI's build and
test steps with those flags before pushing.

## Build release artifacts

```sh
cd Swift
./check-api-compatibility.sh
./build-release-apple-silicon.sh
```

The release script performs two clean arm64 builds, compares normalized Mach-O hashes, excludes experimental binaries, and writes artifacts to `.build/release-artifacts/`. Generated artifacts are never committed.

## Local third-party gate

```sh
cd Swift
./run-third-party-interop.sh
```

The runner launches independent endpoints and writes a consolidated report to `.build/external-interop/third-party-latest.json`. The release gate requires:

- stream exchange with `pywebtransport` / `aioquic`;
- stream exchange with `web-transport-quinn`;
- QUIC DATAGRAM exchange with `web-transport-quinn`;
- stream exchange with `web-transport-quiche`.

Release 1.2.0 passed all four proofs on 11 August 2026.

Releases 1.3.0 and 1.3.1 were gated on the containerized matrix below instead,
which covers the same three implementations and adds a datagram proof, and on the
remote VPS matrix rerun of 14 August 2026. This runner was not rerun for either,
so do not cite it as 1.3.x evidence.

For the focused Python endpoint only:

```sh
cd Swift
./run-pywebtransport-interop.sh
```

## Containerized local matrix

```sh
./Swift/run-docker-interop.sh
```

Builds the third-party peers as Docker containers and runs the client against
them, writing proofs to `.build/docker-interop/`. Unlike the runners above it
needs no external host, so it works on any machine with Docker and in CI.

| Implementation | Exchange |
| --- | --- |
| pywebtransport 0.1.2 / aioquic 1.3.0 | stream, datagram |
| web-transport-quinn 0.11 | stream, datagram |
| web-transport-quiche 0.4 | stream |

Rerun for the 1.3.0 and 1.3.1 release commits: 5/5 proofs across the three
implementations each time.

Rerun for the 1.3.4 and 1.3.5 release commits: 5/5 each time. It mattered for
1.3.4, which changes the QPACK wire encoding.

**Not rerun for 1.3.3.** The host's Docker credential helper
(`docker-credential-desktop`) hangs, so every image pull fails with
`DeadlineExceeded` and no peer can be built. The release therefore claims no
interoperability run of its own. The judgement made in shipping anyway was that
neither change in it can alter a byte on the wire — the acknowledgement tracker is
not used by this repository's client or server, and the other change only adds an
error case — but that is reasoning rather than evidence, and it is recorded here
as such. Rerun the matrix once the credential store is healthy.

`web-transport-quiche` is stream-only because the upstream crate's own echo
example marks datagram support unimplemented.

This is **not** a replacement for the VPS matrix. These peers run on loopback
with self-signed certificates, so they prove protocol interop but not platform
certificate validation or a real network path. Both should be green before a
release claim.

## Browser interop

Browsers are the peer most likely to disagree with a strict implementation, and
they exercise the server accept path that no self-test can. Chrome 148 has been
verified end to end against the listener over both a stream and a datagram,
using `serverCertificateHashes` with the development certificate.

Two things are required and neither is the default:

- `settingsValidation: .interoperable`. Browsers send `:protocol = webtransport`
  rather than the draft-16 `webtransport-h3` token, and do not send
  `SETTINGS_WT_ENABLE_WEBTRANSPORT`, so a strict listener rejects them twice over.
- A certificate the browser will accept. For `serverCertificateHashes` that means
  ECDSA P-256 with a validity window under 14 days, which the development
  certificate satisfies.

## Remote VPS matrix

```sh
cd Swift
./run-vps-third-party-interop.sh
```

Rerun on 16 August 2026 against current code, using Debian GNU/Linux 13 x86_64
endpoints and a Let's Encrypt certificate, with `WEBTRANSPORT_VPS_INTEROP_HOST`
pointed at the publicly resolvable endpoint name. **All seven proofs pass across
all five implementations**, which is the first time the full matrix has been
green: the two peers previously marked "not deployed" were built and deployed on
16 August 2026.

Deploying them was not free, and the notes are worth keeping. `hyperium/h3` needs
three things lined up that nothing tells you about until it fails: `h3-quinn` at
0.0.10 or later, because 0.0.9 pulls its own `h3` 0.0.7 and the traits then cannot
unify with the `h3` 0.0.8 that `h3-webtransport` wants; the
`i-implement-a-third-party-backend-and-opt-into-breaking-changes` feature on `h3`,
which is what exposes the `quic` traits; and the `datagram` feature on `h3-quinn`,
without which its connection type does not implement `DatagramConnectionExt`. The
Erlang peer needs `application:ensure_all_started(webtransport)` before
`start_listener`, or the listener fails on an ETS table its supervision tree has
not created yet. Its `"echo: "` response prefix comes from the bundled
`examples/echo_server.erl`, which is what the runner expects.

| Implementation | Exchange | 16 Aug 2026 |
| --- | --- | --- |
| pywebtransport / aioquic | stream | pass |
| web-transport-quinn | stream | pass |
| web-transport-quinn | datagram | pass |
| web-transport-quiche | stream | pass |
| hyperium/h3-webtransport | datagram | pass |
| erlang-webtransport | stream, datagram | pass |

These are the only proofs in this repository produced with platform system trust
against a CA-issued certificate over a routable network path; every other interop
run is loopback with self-signed certificates and cannot exercise certificate
validation at all. Four of the seven are the set the 1.2.0 release gate required.

The peers must present a certificate valid for the name the client connects to,
because the runner uses `--trust system`. A publicly resolvable name avoids
needing any DNS configuration on the client machine.

The earlier retained five-implementation proof is dated 20 June 2026 and used Debian GNU/Linux 13 x86_64 endpoints:

| Implementation | Recorded version | Proof |
| --- | --- | --- |
| pywebtransport / aioquic | 0.1.2 / 1.3.0 | CONNECT and stream echo |
| web-transport-quinn | 0.11.9 | CONNECT, stream, and DATAGRAM echo |
| web-transport-quiche | 0.4.1 | CONNECT and stream echo |
| hyperium/h3-webtransport | 0.1.2 / h3 main example | CONNECT and DATAGRAM echo |
| erlang-webtransport | `f2d4d8dfe60c` | CONNECT, stream, and DATAGRAM echo |

This older matrix remains useful evidence, but it is not a fresh release claim. Rerun the appropriate gate before making time-sensitive compatibility statements.

## Configured endpoint

`run-external-interop.sh` tests a configured third-party endpoint and writes `.build/external-interop/latest.json`. Provide the endpoint, authority, path, and trust policy through its documented environment variables.

Never commit credentials, private endpoints, certificates, packet captures, or generated proof logs.
