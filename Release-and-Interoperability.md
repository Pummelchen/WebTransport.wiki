# Release and Interoperability

## Continuous integration

`.github/workflows/swift-ci.yml` runs on pushes to `main`, pull requests, and manual dispatch using GitHub's `macos-26` runner.

The job performs these checks in order:

1. Reports the selected Xcode and Swift toolchains.
2. Builds the root Swift package.
3. Emits symbol graphs and converts the DocC catalog.
4. Builds the standalone public API compatibility sample.
5. Produces and verifies release artifacts.
6. Runs the Swift test suite with required CLI binaries and release artifacts.
7. Runs all client conformance scenarios.
8. Runs all server conformance scenarios.

## Release artifacts

From the `Swift/` directory:

```sh
./check-api-compatibility.sh
./build-release-apple-silicon.sh
```

The release script creates reproducibility-checked Apple Silicon command-line binaries and `SHA256SUMS` under `.build/release-artifacts/`. Generated build and proof directories are not committed.

## Local third-party proof

```sh
cd Swift
./run-third-party-interop.sh
```

The runner installs local dependencies under `.build/` when needed, launches independent WebTransport endpoints, and records logs plus a consolidated result in `.build/external-interop/third-party-latest.json`.

Its release gate requires reliable stream exchange against:

- `pywebtransport` / `aioquic`
- `web-transport-quinn`
- `web-transport-quiche`

It also requires a QUIC DATAGRAM exchange against `web-transport-quinn`.

The 1.1.0 release gate passed on 11 August 2026 with all four required proofs: stream exchange against `pywebtransport`/`aioquic`, `web-transport-quinn`, and `web-transport-quiche`, plus DATAGRAM exchange against `web-transport-quinn`.

For the focused Python implementation check:

```sh
cd Swift
./run-pywebtransport-interop.sh
```

## Remote VPS matrix

```sh
cd Swift
./run-vps-third-party-interop.sh
```

The retained VPS proof was recorded on 20 June 2026 against Debian GNU/Linux 13 (trixie) x86_64 endpoints:

| Implementation | Version | Project | Required proof |
| --- | --- | --- | --- |
| pywebtransport / aioquic | pywebtransport 0.1.2, aioquic 1.3.0 | [PyPI](https://pypi.org/project/pywebtransport/) | HTTP/3 CONNECT and stream echo |
| web-transport-quinn | 0.11.9 | [crates.io](https://crates.io/crates/web-transport-quinn/0.11.9) | HTTP/3 CONNECT, stream echo, and DATAGRAM echo |
| web-transport-quiche | 0.4.1 | [crates.io](https://crates.io/crates/web-transport-quiche/0.4.1) | HTTP/3 CONNECT and stream echo |
| hyperium/h3-webtransport | 0.1.2 / h3 main example | [GitHub](https://github.com/hyperium/h3/tree/master/h3-webtransport) | HTTP/3 CONNECT and DATAGRAM echo |
| erlang-webtransport | main `f2d4d8dfe60c` | [GitHub](https://github.com/benoitc/erlang-webtransport) | HTTP/3 CONNECT, stream echo, and DATAGRAM echo |

Interop results are point-in-time evidence. Rerun the appropriate proof before making a current compatibility or release claim.

## Configured external endpoint

`run-external-interop.sh` tests the Swift client against a configured independent endpoint and writes `.build/external-interop/latest.json`.

```sh
cd Swift
WEBTRANSPORT_EXTERNAL_INTEROP_ENDPOINT=host:443 \
WEBTRANSPORT_EXTERNAL_INTEROP_AUTHORITY=host \
WEBTRANSPORT_EXTERNAL_INTEROP_PATH=/ \
WEBTRANSPORT_EXTERNAL_INTEROP_TRUST=system \
./run-external-interop.sh
```

Do not commit credentials, private endpoints, certificates, packet captures, or generated proof logs.
