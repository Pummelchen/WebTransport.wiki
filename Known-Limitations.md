# Known Limitations

This page defines the current boundary of the reference implementation.

## Platform

- The active runtime requires macOS 26, Xcode 27 or later, Swift 6.4 or later, Network.framework, Apple Security, CryptoKit, and Darwin APIs.
- Published command-line artifacts are Apple Silicon Mach-O binaries.
- The project does not currently provide Linux, Windows, browser, or cross-platform Swift runtime support. This boundary is **measured**, not assumed: on the VPS with the mandated Swift 6.4 on Debian 13, exactly two of the eleven Swift library targets compile — `WebTransportQUICCore` and `WebTransportHTTP3Core`, the two wire-format cores — and the other nine each fail on a named Apple module (`Darwin` for the UDP and loopback-test-support targets, `CryptoKit` for the crypto and TLS targets, and `CoreFoundation` through the `WebTransportSecurityShim` C header for the shim and everything above it, including the public `WebTransport` target). The portable path in this repository is the `C99/` implementation, not the Swift one.

## API and runtime scope

- Real client and server sessions use packet transport. Frame transport exists only inside lower-level conformance scenarios.
- The high-level API exposes **peer-initiated** unidirectional streams as receive-only (`WebTransportSession.acceptUnidirectionalStream(maximumInitialBytes:)`, added in 1.4.0, with `WebTransportUnidirectionalStream` carrying an ID and `receive(maximumBytes:)` and no send path). Opening a *locally initiated* unidirectional stream is still not exposed.
- The server admission layer is protocol policy plus connection concurrency and rate limits. It is not application authentication or authorization.
- A session that ends cleanly leaves its QUIC connection to Network.framework. A started `NetworkConnection` cannot be cancelled — the Swift `Network` API exposes no `cancel()` on it, and the new API ties a connection's life to its `NetworkListener.run` handler, which this runtime leaves so a session can outlive the accept — so both peers keep the connection until the peer closes it or QUIC's idle timeout expires. `maxConcurrentConnections` is therefore counted by the runtime, and not handed to `NetworkListener.newConnectionLimit`, which would cap the listener's whole life rather than its concurrency (issue #23, `WT-84`; the remaining connection lingering is `WT-85`).
- Local self-signed trust is development-only and restricted to loopback endpoints. The generated server certificate is likewise refused on non-loopback binds.
- A listener's TLS identity is fixed when the listener is created. Network.framework builds listener parameters once per listener rather than once per connection, so a renewed certificate cannot be swapped in on a live listener; rotation replaces the listener and leaves the port briefly unbound.
- A PKCS#12 identity can only be imported when its certificate names its elliptic curve. macOS cannot build a TLS identity from a certificate whose `SubjectPublicKeyInfo` carries **explicit curve parameters** — the full prime, coefficients, generator, order and cofactor — rather than a named-curve OID such as `prime256v1`. This matters because the macOS system `/usr/bin/openssl` is **LibreSSL 3.3.6**, which emits the explicit form for an EC key, so the most obvious command on this platform produces a bundle that cannot be served. Importing one throws a `WebTransportNetworkRuntimeError` naming the cause; before the exception boundary was added it terminated the process (issue #20). Generate the certificate with a tool that emits a named curve — OpenSSL 3.x does by default — or convert it with `openssl ec -param_enc named_curve`. RSA identities are unaffected.
- `.certificateChain(chainDER:privateKeyDER:keyKind:)` requires the private key in the encoding Apple's `SecKeyCreateWithData` expects — what `SecKeyCopyExternalRepresentation` returns for that private key, which for EC is Apple's raw private form (97 bytes for P-256, 145 for P-384, 199 for P-521), not the smaller public point and not DER. DER in the forms `openssl` emits (SEC1 `EC PRIVATE KEY` or PKCS#8 `PRIVATE KEY`) is rejected, as is an RSA key that is not the PKCS#1 layout Apple exports. The call throws, and the error names the expected form and byte length. The accepted encoding is documented on the case and in [[Getting Started|Getting-Started]], which is the practical way around it.
- Serving browsers requires `settingsValidation: .interoperable`. The default is `.draft16Strict`, which rejects peers implementing earlier revisions — browsers among them.

## Session establishment reliability

Session establishment is reliable on a machine that is not saturated, and
degrades under heavy CPU contention.

| Host state | 1.3.0 | 1.3.1 |
| --- | --- | --- |
| Idle (load ~1.5 on 8 cores) | 0 / 4000 | 0 / 4000 |
| Every core saturated (load ~30) | 21 / 2400 (0.88%) | 28 / 2400 (1.17%) |

Measured on four otherwise unused Mac minis, paired and interleaved, using the
published release binaries. The two releases are indistinguishable under load; the
difference shown is noise.

Two real defects were found and fixed along the way — inbound streams discarded
when they arrived before a handler was attached, and a stream delivered twice
being processed twice — and the
`unknown WebTransport stream marker: 0` failure has not been observed since the
second of those. Neither fix changes the load sensitivity above, and earlier
figures on this page attributing a rate improvement to them were measured on a
loaded development machine and did not reproduce. See the Phase 05 section of
the [[Swift tracker|Project-Tracker-Swift]], where it is now recorded with a row (`WT-221`).

**The cause is below this package.** Network.framework can drop an inbound QUIC
stream on a saturated host. When the stream it drops is the peer's HTTP/3 control
stream, neither end can proceed and both wait until they time out. This
reproduces with a standalone `NetworkListener<QUIC>` and `NetworkConnection<QUIC>`
— no HTTP/3, no WebTransport — losing one of three peer-opened streams in 13 of
1600 connections on saturated receivers, which is the rate seen here.

Nothing in this package can recover such a connection, because the stream is never
resent. That is also why a longer deadline is wasted: measured under identical
load, 6 second and 60 second timeouts failed at the same rate. The runtime reports
`WebTransportNetworkRuntimeError.peerControlStreamNotDelivered` rather than a bare
timeout, so the condition is recognisable in a log. **Treat it as a signal to open
a new connection**, not to wait longer.

Reported to Apple as **FB24354509**, "Network.framework QUIC: an inbound stream is
silently never delivered to `inboundStreams` on a busy host", with a standalone
reproducer attached. Open as of 16 August 2026. The remedy is on the transport's
side; this package can only recognise the condition and report it.

Note when investigating anything in this area: enabling the debug log suppresses
the failure entirely, so it cannot be observed with instrumentation on the
delivery path. See the Phase 05 section of the [[Swift tracker|Project-Tracker-Swift]] for how it was caught, and
[[Development and Testing|Development-and-Testing]] for how to inspect a hung
session without perturbing it.

## Repository scope

- `C99/` is complete as an implementation but not as an interop matrix: **Phases 0 to 9 are finished and Phase 10, the test port, is under way**. The tree builds three CLI tools (`wt-client-c99`, `wt-server-c99` and `wt-conformance-c99`) and both session directions complete a whole WebTransport session and message exchange against an independent implementation in a container, and the CLIENT direction does so against **all three** peers this repository can start (`pywebtransport`/`aioquic`, `quinn` and `quiche`), with 53 conformance scenarios and 93 CTest suites green in debug, release and ASan+UBSan. What remains open is listed on the [[C99 tracker|Project-Tracker-C99]] and nowhere else: the server direction covers one peer rather than a matrix (`WT-153`), no CI job runs the suite on FreeBSD (`WT-223`, the platform is measured by hand), the native Windows leg is `continue-on-error` (`WT-224`), and the plan's Debian 13 leg runs on Ubuntu (`WT-225`). The whole tree compiles and links for Windows under mingw with warnings-as-errors and that step is enforced in CI (`WT-134`, closed); the 1.3.8 and 1.4.0 release assets are published. The README's "Phase 10 is under way" sits against the Definition-of-Done's "met" and is `WT-226`. One thing is NOT a gap but a
scope decision, recorded so it is not re-derived from the absence of code: connection MIGRATION is out of scope —
a connection has one peer address, given when it is attached, and a caller that needs to move a session
re-establishes it, while path VALIDATION the connection now drives itself (`WT-172`).
- The root and nested Swift package manifests have intentionally different product sets and must be kept synchronized for shared modules. `Swift/check-manifest-sync.sh` enforces this in CI.
- Formatting is described by `.swift-format` and enforced in CI as a blocking gate. Run `swift format --recursive --in-place Swift/Sources Swift/Tests` before pushing.

## Evidence boundaries

- Releases 1.3.0 and 1.3.1 were published on 15 August 2026, and 1.3.3, 1.3.4 and 1.3.5 on 16 August 2026. Release 1.3.6 was published on 12 September 2026, release 1.3.7 on 13 September 2026 and release 1.3.8 on 13 September 2026; all four are defect-fix releases: they change no protocol behaviour, so their evidence is unit, conformance, sanitizer and reproducibility coverage rather than a new interoperability run. Release 1.2.0 passed the local four-proof interoperability gate on 11 August 2026.
- **The published binaries' `--scenario all` needs a checkout for two of its forty scenarios.** `release-products` and `release-script-stale-spikes` read `Package.swift` and `Swift/build-release-apple-silicon.sh` from the working directory to assert properties of the source tree, so they cannot be attempted outside one. They are now reported as **skipped with their reason** rather than failed: from a directory that holds only the downloaded assets the summary reads `passed=38 failed=0 skipped=2 total=40` and the process exits **3** (nothing failed, something was not attempted) instead of `passed=38 failed=2`. Inside a checkout the run is `passed=40 failed=0 skipped=0` and exits 0. Closed as `WT-186`; the exit statuses mirror the C99 report's own.
- The remote matrix was rerun on 16 August 2026 and passed all 7 proofs across all 5 implementations: pywebtransport/aioquic (stream), web-transport-quinn (stream and datagram), web-transport-quiche (stream), hyperium/h3-webtransport (datagram), and erlang-webtransport (stream and datagram). Unlike the containerized matrix these ran with platform system trust against a CA-issued certificate over a routable path.
- The seven-proof matrix was re-run in September 2026 against the parallel peer set (`wt2-*`) with per-peer `:protocol` token selection: **7 of 7 across five implementations, every proof on attempt 1, in two independent runs** (`C99/out/vps-interop-f02b-run{1,2}`). That supersedes the June evidence for hyperium/h3-webtransport and erlang-webtransport; the peer set is stood up by hand on the VPS, whose original containers' certificate expires 18 September 2026 (`WT-196` on the [[tracker|Project-Tracker]]).
- The containerized matrix and browser verification cover protocol interop only: loopback, self-signed certificates.
- Approximately 21,000 of the Swift source lines have been reviewed by pattern analysis rather than read line by line. Passing tests establish that the code does what its authors intended, not that their intent matches the specification.
- Generated proofs and release artifacts under `.build/` are local evidence and are not source-controlled.

## Changes requiring deliberate review

- trust policy, certificate handling, TLS/QUIC key state, or public log redaction;
- parser, buffering, flow-control, and resource limits;
- supported platform or Swift/macOS baseline;
- release reproducibility or interoperability gates;
- claims that planned language ports are implemented.
