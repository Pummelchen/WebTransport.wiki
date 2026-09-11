# Project Tracker

The single place where known work on WebTransport is recorded: what is being
worked on, what has been fixed, and what is known but not yet scheduled. Update
this page whenever a change lands on `main` or a new defect or task is identified.

Last updated: 12 September 2026, after the PKCS#12 identity-diagnostics changes.

## How to use this page

- A row leaves **Open work** when the change is merged to `main` and the
  documentation is updated, and moves to **Resolved**.
- `Ref` is the GitHub issue number where one exists. Work discovered while fixing
  something else is recorded here first, then filed as an issue.
- Severity follows the repository label scheme: **P0** blocks a release or breaks
  core functionality or creates a security risk, **P1** is required for MVP or
  release readiness, **P2** is important but not blocking.

## Open work

| Ref | Severity | Area | Item | Notes |
| --- | --- | --- | --- | --- |
| — | — | C99, CPP | `C99/` and `CPP/` remain planning skeletons with no protocol implementation. | A standing scope statement rather than a scheduled task: status must remain "planned" until runnable code and equivalent evidence exist, and there is no plan to start either port. See [[Implementation Status|Implementation-Status]]. |

Nothing else is outstanding. Everything below was open earlier and is now closed;
it is kept so the reasoning is not lost and the same ground is not covered twice.

## Resolved

| Ref | Severity | Area | Item | Outcome |
| --- | --- | --- | --- | --- |
| [#20](https://github.com/Pummelchen/WebTransport/issues/20) | P1 | transport | A PKCS#12 bundle with explicit elliptic-curve parameters terminated the process with an uncatchable `NSException` instead of throwing. | `SecPKCS12Import` now runs behind an Objective-C exception boundary in the new `WebTransportSecurityShim` target, so `listen(on:)` throws a `WebTransportNetworkRuntimeError` naming the cause. Regression fixtures under `Swift/Tests/WebTransportNetworkRuntimeTests/Resources/`. |
| [#21](https://github.com/Pummelchen/WebTransport/issues/21) | P1 | api, docs | `.certificateChain` accepted only Apple's private-key representation while the parameter name invited DER, and the failure was a bare `OSStatus -50`. | Documented the required encoding on the case and on `makePrivateKey`, with a worked example; the error now names the expected form, byte length, and rejected encodings; [[Getting Started|Getting-Started]] gained a server-identity section covering this and the explicit-curve constraint. Two tests pin the diagnostic. |
| [#22](https://github.com/Pummelchen/WebTransport/issues/22) | P2 | transport | Reject explicit-parameter bundles before the import rather than after it raises. | Closed as not planned, reasoning recorded on the issue: the certificate bag is encrypted, so a pre-flight check needs PKCS#12 PBE decryption and an ASN.1 walk in the trust path, and it would be narrower than the exception boundary it was meant to replace. Revisit if macOS exposes the certificate without going through the raising import, or if the `usually` hedge proves misleading in practice. |
| — | P2 | api | `makeFromPKCS12` used `as!` to read `kSecImportItemIdentity`. | Replaced with a type-identifier check and a justified `unsafeDowncast`; `as? SecIdentity` is not usable because the compiler treats a conditional CoreFoundation downcast as infallible. |
| — | P2 | transport | The public error spliced Security.framework's raw exception reason into `invalidTransport`. | Reason dropped from the public error, per the [[Security and Trust|Security-and-Trust]] rule on framework- and peer-supplied text. The exception name is kept because it is stable and useful, and a test pins that the reason does not reappear. |
| — | P2 | docs | Issue #20's own diagnosis was inaccurate in three places: the library does not call `SecKeyCopyExternalRepresentation` on the failing path, the exception is synchronous rather than raised through an async continuation, and the trigger is explicit curve parameters rather than EC keys as such. | Corrected on the issue and in the fix commit message, so the resolution is not later misread as "EC keys are unsupported". |
| [#2](https://github.com/Pummelchen/WebTransport/issues/2)–[#13](https://github.com/Pummelchen/WebTransport/issues/13) | — | config, transport, tests, docs | The v1.0 readiness programme: planning labels and milestones, README installation guidance, documentation entrypoint, client/server example, MVP connection lifecycle, coverage guidance, error-handling audit, security review, CI diagnostics, setup and troubleshooting docs, interoperability evidence, and the release checklist. | Closed 10 August 2026. |

## Recurring maintenance

| Item | When |
| --- | --- |
| Re-run the remote interoperability matrix | Before any release that touches the CONNECT path, settings, or QPACK |
| Re-check the Apple Feedback Assistant report **FB24354509** | Open as of 16 August 2026; see [[Known Limitations|Known-Limitations]] |
| Confirm release artifacts reproduce | Every release, via `Swift/build-release-apple-silicon.sh` |
| Investigate the Thread Sanitizer suite's sensitivity to host load | The process-spawning tests (`webTransportCLIProcessConcurrentClientsAgainstSingleServer`, `webTransportCLIProcessPortBindingAndOccupiedPortHandling`, `webTransportClientServerNetworkSessionExposesCloseLifecycle`) time out under `swift test --sanitize=thread` on a loaded development machine. Reproduced on the **unmodified** tree at `b1c5625`, so it predates the PKCS#12 change and is not a data race: the suite reports no Thread Sanitizer warnings, and the same tests pass in isolation. CI on GitHub-hosted runners was green for 1.3.5. Either raise the timeouts for sanitizer runs, or record the expected configuration. |
| Revisit the identity error contract if macOS changes behaviour | The `#20` regression test pins macOS 26 behaviour, where the import raises rather than returning a status. A change there should be a deliberate decision, not a silent test failure. |
