# Release and Interoperability

Release claims are tied to a tagged source revision, CI run, reproducible artifacts, and dated interoperability evidence.

## Current release

[WebTransport Swift 1.2.0](https://github.com/Pummelchen/WebTransport/releases/tag/1.2.0) was published from commit `d433de1` on 11 August 2026.

| Artifact | Platform | SHA-256 |
| --- | --- | --- |
| `WebTransportClient` | macOS arm64 | `9cbbbdb5413b6b5b1538b078c56995f88cbceab35d40c8d09eda5a2aa11d5f39` |
| `WebTransportServer` | macOS arm64 | `0c22aec9d9768757c112efb313c56087dd82393301e30e85bfad29ae450c8505` |
| `SHA256SUMS` | Checksum manifest | Included with the release |

The published assets were downloaded after release and verified against `SHA256SUMS`.

## Continuous integration

`.github/workflows/swift-ci.yml` runs on pull requests, pushes to `main`, and manual dispatch using GitHub's `macos-26` runner. It:

1. reports the Xcode and Swift toolchains;
2. verifies the two package manifests agree on every shared target;
3. lints formatting (advisory);
4. builds the root package;
5. emits symbol graphs and converts the DocC catalog;
6. builds a standalone public API consumer;
7. produces and verifies reproducible release artifacts;
8. runs the complete Swift test suite with artifact checks enabled;
9. runs all 40 client and 40 server conformance scenarios.

Two further jobs run in parallel:

- **Fuzz peer-facing parsers / ASan** — the peer-input corpus at a large budget under AddressSanitizer.
- **Thread Sanitizer** — the in-process suite, excluding the subprocess suites whose wall-clock timeouts the sanitizer's slowdown exceeds.

The [1.2.0 release-commit run](https://github.com/Pummelchen/WebTransport/actions/runs/31460537265) passed every step that existed at the time.

All three jobs are green on current `main`. Note that the build step compiles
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

Rerun on 14 August 2026 against current code, using Debian GNU/Linux 13 x86_64
endpoints and a Let's Encrypt certificate, with `WEBTRANSPORT_VPS_INTEROP_HOST`
pointed at the publicly resolvable endpoint name:

| Implementation | Exchange | 14 Aug 2026 |
| --- | --- | --- |
| pywebtransport / aioquic | stream | pass |
| web-transport-quinn | stream | pass |
| web-transport-quinn | datagram | pass |
| web-transport-quiche | stream | pass |
| hyperium/h3-webtransport | datagram | not deployed |
| erlang-webtransport | stream, datagram | not deployed |

Those four passes are the proofs the 1.2.0 release gate required. They are the
only evidence in this repository produced with platform system trust against a
CA-issued certificate over a routable network path; every other interop run is
loopback with self-signed certificates and cannot exercise certificate
validation at all.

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
