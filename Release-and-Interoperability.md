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
2. builds the root package;
3. emits symbol graphs and converts the DocC catalog;
4. builds a standalone public API consumer;
5. produces and verifies reproducible release artifacts;
6. runs the complete Swift test suite with artifact checks enabled;
7. runs all 40 client and 40 server conformance scenarios.

The [1.2.0 release-commit run](https://github.com/Pummelchen/WebTransport/actions/runs/31460537265) passed every step.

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

## Remote VPS matrix

```sh
cd Swift
./run-vps-third-party-interop.sh
```

The retained five-implementation VPS proof is dated 20 June 2026 and used Debian GNU/Linux 13 x86_64 endpoints:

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
