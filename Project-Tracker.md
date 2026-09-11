# Project Tracker

The single place where known work on WebTransport is recorded: what is being
worked on, what has been fixed, and what is known but not yet scheduled. Update
this page whenever a change lands on `main` or a new defect or task is identified.

Last updated: 12 September 2026, at commit `b1c5625` plus the PKCS#12 exception
boundary change.

## How to use this page

- A row leaves **Open work** when the change is merged to `main` and the
  documentation is updated, and moves to **Resolved**.
- `Ref` is the GitHub issue number where one exists. Work discovered while fixing
  something else is recorded here first, then filed as an issue.
- Severity follows the repository label scheme: **P0** blocks a release or breaks
  core functionality or creates a security risk, **P1** is required for MVP or
  release readiness, **P2** is important but not blocking.

## Resolved

| Ref | Severity | Area | Item | Evidence |
| --- | --- | --- | --- | --- |
| [#20](https://github.com/Pummelchen/WebTransport/issues/20) | P1 | transport | A PKCS#12 bundle with explicit elliptic-curve parameters terminated the process with an uncatchable `NSException` instead of throwing. `SecPKCS12Import` now runs behind an Objective-C exception boundary in the new `WebTransportSecurityShim` target, so `listen(on:)` throws a `WebTransportNetworkRuntimeError` naming the cause. | Exception caught and converted; 276 package tests, both 40-scenario conformance suites, and the strict memory-safety, concurrency, formatting, and manifest-sync gates pass. Regression fixtures under `Swift/Tests/WebTransportNetworkRuntimeTests/Resources/`. |
| [#2](https://github.com/Pummelchen/WebTransport/issues/2)–[#13](https://github.com/Pummelchen/WebTransport/issues/13) | — | config, transport, tests, docs | The v1.0 readiness programme: planning labels and milestones, README installation guidance, documentation entrypoint, client/server example, MVP connection lifecycle, coverage guidance, error-handling audit, security review, CI diagnostics, setup and troubleshooting docs, interoperability evidence, and the release checklist. | Closed 10 August 2026. |

## Open work

Ordered by severity, then by the sequence a contributor should pick them up.

| Ref | Severity | Area | Item | Notes |
| --- | --- | --- | --- | --- |
| — | P1 | api, docs | `.certificateChain(chainDER:privateKeyDER:keyKind:)` accepts only the private-key encoding that Apple's `SecKeyCreateWithData` expects — for P-256, the raw 65-byte uncompressed point from `SecKeyCopyExternalRepresentation`. DER in the forms `openssl` produces (SEC1 `EC PRIVATE KEY` or PKCS#8 `PRIVATE KEY`) is rejected with `OSStatus -50`. | The call throws correctly, so this is a documentation and diagnostic gap rather than a crash. The parameter is undocumented, so a caller cannot know which encoding to supply. Either document the required form with an example, or accept both. |
| — | P1 | transport, docs | The constraint behind the issue #20 fix is now reported at failure time but is not documented where an operator would look for it: macOS cannot build a TLS identity from a certificate whose `SubjectPublicKeyInfo` carries explicit elliptic-curve parameters, and the system `/usr/bin/openssl` is LibreSSL 3.3.6, which emits exactly that. | Add to [[Known Limitations|Known-Limitations]] and [[Getting Started|Getting-Started]] with the named-curve workaround (`openssl ec -param_enc named_curve`, or generate with OpenSSL 3.x). |
| — | P2 | transport | Reject explicit-parameter EC bundles before the import with a message that names the encoding, instead of relying on the exception boundary to report it after the fact. | Requires parsing the certificate inside the bundle, which the project deliberately does not do today. The exception boundary already prevents the crash, so this is a diagnostic improvement rather than a correctness fix. |
| — | P2 | api | `ServerIdentityResolver.makeFromPKCS12` uses `as!` when reading `kSecImportItemIdentity` from the import result. | The forced cast is currently safe because the key is present whenever the import succeeds, but an unchecked cast in the trust path is worth replacing with a checked read. |
| [#20](https://github.com/Pummelchen/WebTransport/issues/20) note | P2 | docs | The issue's own diagnosis is inaccurate in three places: the library does not call `SecKeyCopyExternalRepresentation` on the failing path, the exception is synchronous rather than raised through an async continuation, and the trigger is explicit curve parameters rather than EC keys as such. | Corrected in the fix and its commit message; recorded here so the resolution is not later misread as "EC keys are unsupported". |
| — | — | C99, CPP | `C99/` and `CPP/` remain planning skeletons with no protocol implementation. | Status must remain "planned" until runnable code and equivalent evidence exist. See [[Implementation Status|Implementation-Status]]. |

## Recurring maintenance

| Item | When |
| --- | --- |
| Re-run the remote interoperability matrix | Before any release that touches the CONNECT path, settings, or QPACK |
| Re-check the Apple Feedback Assistant report **FB24354509** | Open as of 16 August 2026; see [[Known Limitations|Known-Limitations]] |
| Confirm release artifacts reproduce | Every release, via `Swift/build-release-apple-silicon.sh` |
| Investigate the Thread Sanitizer suite's sensitivity to host load | The process-spawning tests (`webTransportCLIProcessConcurrentClientsAgainstSingleServer`, `webTransportCLIProcessPortBindingAndOccupiedPortHandling`, `webTransportClientServerNetworkSessionExposesCloseLifecycle`) time out under `swift test --sanitize=thread` on a loaded development machine. Reproduced on the **unmodified** tree at `b1c5625`, so it predates the PKCS#12 change and is not a data race: the suite reports no Thread Sanitizer warnings, and the same tests pass in isolation. CI on GitHub-hosted runners was green for 1.3.5. Either raise the timeouts for sanitizer runs, or record the expected configuration. |
| Revisit the `#20` error contract if macOS starts importing explicit-parameter certificates | The regression test pins macOS 26 behaviour, where the import raises rather than returning a status. A change there should be a deliberate decision, not a silent test failure. |
