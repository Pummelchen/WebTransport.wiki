# Release and Interoperability

A release claim is tied to a tagged source revision, a green CI run, reproducible artifacts with checksums, and dated interoperability evidence. This page states the current release, how a release is cut, and what interoperability has actually been proven — and against which peers.

## Current release

**WebTransport 1.8**. It is the project's release, not one library's: it carries both libraries, one artifact each, under one tag, with the source of both as the Release's own source archives. **The protocol target moves to `draft-ietf-webtrans-http3-17`** (2 November 2026, WG Last Call) in both libraries: the §9.2 `SETTINGS_WT_ENABLED` codepoint is now `0x20b8933b`, the §7.1 version selection is implemented — including a LEGACY answer for the pre-draft-16 advertisement every third-party peer this tree interoperates with actually sends — the §5.5/5.6 flow-control baseline anchors a FINAL session's first grant to the peer's SETTINGS, and a §4.4 reset whose code falls outside the application-error range carries no application error code. The Swift strict profile renames to `.draft17Strict` (source-breaking for anyone naming the case); `.interoperable` is the way to serve draft-16-era peers. The wire formats are unchanged between the drafts, and `WT_ABI_VERSION` stays at 2. Read the release's own notes, which are the changelog.

| Artifact | Contents |
| --- | --- |
| `WebTransport-swift-1.8-macos-arm64.tar.gz` | `WebTransportClient`, `WebTransportServer`, `SHA256SUMS`, `LICENSE`, `THIRD_PARTY_NOTICES.md`, `README-binaries.txt`. |
| `WebTransport-c99-1.8-macos-arm64.tar.gz` | `libwebtransport.1.8.dylib` and `libwebtransport.a`, the 64 installed public headers, the `find_package(webtransport_c99)` CMake package, the three `wt-*-c99` tools, `LICENSE`, `THIRD_PARTY_NOTICES.md`, `README-binaries.txt` (which names the OpenSSL 3 runtime dependency). |

Each archive has its SHA-256 beside it as `<archive>.sha256`. Every Mach-O in both archives is thin `arm64` (M1 and later). They are ad-hoc signed, not Developer ID signed, and not notarized, so Gatekeeper quarantines them on first run:

```sh
shasum -a 256 -c WebTransport-swift-1.8-macos-arm64.tar.gz.sha256
tar -xzf WebTransport-swift-1.8-macos-arm64.tar.gz
shasum -a 256 -c SHA256SUMS
xattr -dr com.apple.quarantine WebTransportClient WebTransportServer
./WebTransportServer --scenario all
```

The published binaries run `--scenario all` as `passed=40 failed=0 skipped=0` inside a checkout. From a directory that holds only the downloaded assets the two source-tree scenarios are reported as skipped, so the run reads `passed=38 failed=0 skipped=2` and exits **3** — nothing failed, two scenarios could not be attempted.

## How a release is cut

**Read [`RELEASE.md`](https://github.com/Pummelchen/WebTransport/blob/main/RELEASE.md) first.** It is this repository's release standard, edited here and nowhere else, and it carries both the general rules and this repository's own section. Do not improvise a release from this page.

The entry point is the repository's release script:

```sh
./release-macos-arm64.sh              # dry run
./release-macos-arm64.sh --publish    # publish the Release
./release-macos-arm64.sh --republish  # correct a published Release in place
```

It builds and packs both archives and is a dry run unless explicitly told to publish. Do not restate the standard — read it. The points that are enforced by a failing check rather than by convention:

- **Apple Silicon only.** Native `arm64`; never `--arch x86_64`, never a universal binary. The script asserts `lipo -archs` is exactly `arm64` on every Mach-O it ships before packaging.
- **Every release carries the artifacts**, with a digest beside each. A tag alone is not a release.
- **Identity is single-sourced and enforced.** `VERSION` is the source, mirrored in the C99 header and in `WebTransportVersion.swift`, and `./Swift/check-version-sync.sh` fails on a mismatch. The two libraries always carry the same version.
- **Reproducibility.** `./Swift/build-release-apple-silicon.sh` performs two clean builds and compares normalized Mach-O hashes, so the published checksums can be rebuilt from source.
- **A check that cannot run is reported *not checked***, and the release notes name it.

## Continuous integration

| Workflow | Legs |
| --- | --- |
| `.github/workflows/swift-ci.yml` | `macos-swift` on the `xcode-27` image: toolchain assertion, manifest sync, version sync, target imports, `swift format lint --strict`, both manifests built with the strict diagnostics, DocC conversion, API-compatibility consumer, reproducible release artifacts, the package tests with artifact checks enabled, the nested test target, the library smoke pair, and both 40-scenario CLI suites. Plus `fuzz-peer-input` (20000 iterations under AddressSanitizer) and `thread-sanitizer` (the in-process suite, skipping `CLIProcess` / `ReleaseArtifacts`). |
| `.github/workflows/c99-ci.yml` | A `macos-26`/clang and `ubuntu-24.04`/gcc and `ubuntu-24.04`/clang matrix building Debug and Release and running the suite under ASan+UBSan; a `linux-debian13` leg in a `debian:trixie` container; a `freebsd` leg that boots a FreeBSD 15.1 VM and runs the same configure, build and ctest there; the RFC-vector, package, matrix, portability, static-analysis, cppcheck and workflow-file checks; `windows-wine` (mingw cross-build, then every test binary under Wine); the enforced `windows-native` job on `windows-latest` (MSYS2 MINGW64); and the two compiler variants Phase 12 names, `msvc` and `clang-cl`, running the same configure, build and 97-test ctest. |
| `.github/workflows/security-scan.yml` | gitleaks 8.30.1 over full history; trivy 0.74.0 over the tree. See [Security and Trust](Security-and-Trust). |

[[Development and Testing|Development-and-Testing]] has the exact command behind each gate and what it proves.

## Interoperability evidence

Interoperability is the only check that can find a defect both ends of this repository share. Every run below uses the C99 client or the Swift client as the tested side.

### Routable host, system trust

The strongest evidence in this repository: a client against independent implementations on a routable network path with `--trust system`, so the certificate chain is validated against the platform trust store and the name is checked rather than bypassed.

**The reproducible C99 count is 7 of 7.** The matrix was re-run for 1.5.0 on 17 September 2026: the certificate for `pummelchen.91.99.176.243.nip.io` is issued and renewed automatically again, the ten peers serve it, and all five implementations pass all seven proofs, every one on its first attempt and every one under `--trust system`. Its first attempt at the re-run reproduced five because the deployed `wt-erlang` image was stale -- it kept only the first certificate in the PEM and served the leaf alone, and it predated `C99/tests/interop/peer/patch-erlang-chain.py`; rebuilt from the patched source, all five published ports verify. The environment is now reproducible from the repository (`C99/tests/interop/deploy-vps-peers.sh`, `reset-vps-peers.sh`, `sync-vps-peer-certificates.sh`), which is `WT-196` on the tracker, closed in `3de080b`.

| Run | Peers | Proofs |
| --- | --- | --- |
| C99 client, 17 September 2026 (re-run for 1.5.0, `C99/scripts/run-vps-third-party-interop.sh`), Debian 13 x86_64 | `pywebtransport`/`aioquic` (stream), `web-transport-quinn` 0.11.9 (stream and datagram), `web-transport-quiche` 0.4.1 (stream), `hyperium/h3-webtransport` 0.1.2 (datagram), `erlang-webtransport` `f2d4d8dfe60c` (stream and datagram) | **7 of 7**, every proof on attempt 1, all under `--trust system` |
| C99 client, 17 September 2026 (after the capsule `DATA`-framing fix, `eb2a3f2`, `C99/scripts/run-vps-third-party-interop.sh`), Debian 13 x86_64 | the same five implementations | **7 of 7**, every proof on attempt 1, all under `--trust system` — a regression check rather than a proof of the framing, because the echo proofs do not assert capsule semantics; the framing itself is asserted by the conformance scenarios |
| C99 client, **13 November 2026** (first run on the draft-17 tree, `run-vps-third-party-interop.sh`), Debian 13 x86_64 | the same five implementations | **7 of 7**, all under `--trust system`. The first attempt on the draft-17 tree failed 5 of 7: every peer advertises WebTransport only through the earlier drafts' settings (`0x2b603742=1`, two of them also `0xc671706a=1`, captured from the wire), and the new client-side 2xx gate refused an advertisement it did not recognise -- fixed by the §7.1 negotiation growing a LEGACY answer (`8a094ee`), after which all seven passed. The server direction -- pywebtransport and quic-go clients against `wt-server-c99` on the draft-17 tree -- is **2 of 2**, after the peer containers were moved to the interpreter the repository targets (`d8a9f58`, `cb23422`, `e6f6a05`). The Swift client's matrix ran **7 of 7** the same day (`Swift/run-vps-third-party-interop.sh`). |
| C99 client, 13 September 2026 (`C99/scripts/run-vps-third-party-interop.sh`), Debian 13 x86_64 | the same five implementations | **7 of 7**, every proof on attempt 1, reproduced by two independent full runs — the same figure the 1.5.0 re-run above reproduces |
| Swift client, 17 September 2026 (`Swift/run-vps-third-party-interop.sh`, after the `WT-261` fix, `07a06a8`) | The same five implementations | **7 of 7**, every proof on attempt 1, all under `--trust system`, with the transport address and the certified name deliberately separated: the client dials `91.99.176.243` while `--authority` names `pummelchen.91.99.176.243.nip.io`. That pair is what failed every proof on the TLS handshake when this runner was first restored, which is how `WT-261` was found; it now connects, and `--authority wrong.example.com` (as well as the pre-fix behaviour of validating the dialled address) is still refused by a TLS alert error at the peer. |

**The environment is reproducible from the repository, and that was measured cold.** On 17 September 2026, from a **fresh clone** of `main` (`3bf3a3e`) on a host whose five peer images, the `python:3.12-slim`, `rust:1-slim`, `debian:trixie-slim` and `erlang:26-alpine` bases and the whole builder cache had been removed, `C99/tests/interop/deploy-vps-peers.sh` built and started all five peers in **7 m 38 s** — three Rust peers from a cold crates index, and the erlang one cloned at its pinned commit and patched — each reporting its listener. The suite then passed **7 of 7** against them, every proof on its first attempt. Nothing is reused from a previous deployment and nothing is typed by hand.

The runner counts `testedImplementationCount`, `passedProofCount`, `requiredProofCount` and `allPassed` from the proof files rather than asserting what the run expected. Two of the five peers needed a patch before they could pass — `erlang-webtransport` did not send its certificate chain and `web-transport-quinn` never advertised QUIC DATAGRAM — and both patches are kept under `C99/tests/interop/peer/`, because an interop result whose peer setup is not recorded is not reproducible. `erlang-webtransport` stops accepting after a couple of sessions, so the runner resets the peer set between proofs when told to (`WEBTRANSPORT_VPS_INTEROP_RESET`).

### Containers, loopback, self-signed

| Run | Direction | Peers |
| --- | --- | --- |
| `C99/scripts/run-container-interop.sh [peer …]` | C99 client → peer server | `pywebtransport`/`aioquic`, `web-transport-quinn`, `web-transport-quiche` (default: all three). One Docker network, the client in the peer's own network namespace. |
| `C99/scripts/run-container-interop-server.sh` | peer client → `wt-server-c99` | `pywebtransport` and `go` (quic-go/webtransport-go 0.11.0, `C99/tests/interop/peer/go-client/`). This is the C99 **server** direction's independent evidence: two clients, because one is not a matrix, and the second is what found `WT-258` — the listener required a non-empty client Source Connection ID, which RFC 9000 §5.1 lets a client leave empty. |
| `./Swift/run-docker-interop.sh` | Swift client → peer server | `pywebtransport`, `quinn`, `quiche` (5 proofs). |
| `cd Swift && ./run-third-party-interop.sh` | Swift client → peer server | The four-proof release gate: stream against `pywebtransport`/`aioquic`, stream and datagram against `web-transport-quinn`, stream against `web-transport-quiche`. Writes `.build/external-interop/third-party-latest.json`. |

A successful C99 client run reports `"connectAccepted":true "responseStatus":200` with `received 13 byte(s)`; the peer logs `stream in: 13 bytes` / `stream echoed`. Exit 0 with `container interop: unsupported -- Docker is not available` when Docker is absent — that is a skipped check, not a pass. Run on 17 September 2026 after `WT-259` repaired both runners: the three client-direction peers and both server-direction clients complete their exchange. Both container runners build the C99 tools from `C99/tests/interop/client/Dockerfile`, whose build context must be the **repository root** — CMake's lockstep gate reads `../VERSION`, so a `C99/` context fails at configure; and the client-direction runner names the `:protocol` token each peer requires (`legacy` for all three, which predate the draft-16 rename).

### Browser

Chrome has been verified end to end against the Swift listener over both a stream and a datagram, using `serverCertificateHashes` with the development certificate. Two settings are required and neither is the default:

- `settingsValidation: .interoperable`, because browsers send `:protocol = webtransport` rather than the draft-16 token and do not send `SETTINGS_WT_ENABLE_WEBTRANSPORT`.
- A certificate the browser will accept: for `serverCertificateHashes`, ECDSA P-256 with a validity window under 14 days, which the development certificate satisfies.

### Testing a configured endpoint

`Swift/run-external-interop.sh` tests an endpoint you name and writes `.build/external-interop/latest.json`; it takes the endpoint, authority, path and trust policy from its documented environment variables. `Swift/run-pywebtransport-interop.sh` runs the Python peer alone.

## Evidence boundaries

- **Container and browser runs are loopback with self-signed certificates.** They prove protocol interoperability; they cannot exercise platform certificate validation or a real network path. Only the routable-host runs use `--trust system`.
- **The C99 server direction is proven against one independent client.** The client directions cover the full peer sets above.
- **Generated proofs are local.** Material under `.build/` and `C99/out/` is not source-controlled, so a claim is only as fresh as its run.
- **Per-release evidence is not automatic.** A defect-fix release that changes no wire encoding stands on the most recent interoperability run for the encoding and its own unit, conformance, sanitizer and reproducibility coverage; the release notes say which. Re-run the appropriate runner before making a time-sensitive compatibility statement.
- **The upstream peers move.** Recorded versions and dates are part of the evidence; a peer's current release may behave differently.
