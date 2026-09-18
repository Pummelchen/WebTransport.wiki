# Project Tracker

The tracker is split by library, so each page lists one library's work and nothing else:

- [[Project Tracker — Swift|Project-Tracker-Swift]] — the Swift package.
- [[Project Tracker — C99|Project-Tracker-C99]] — the portable C99 library under `C99/`.
- this page — the index, the conventions, and the work that belongs to neither library on its own.

**Current release: [1.5.2](https://github.com/Pummelchen/WebTransport/releases/tag/1.5.2)**,
published 18 September 2026 from `397b047`, carrying both libraries as one artifact each with a
`.sha256` beside it. It is one Swift fix and nothing else: a `.pkcs12` server identity now resolves on
a host with **no unlocked keychain** (`WT-262`), which is what a headless daemon and a CI job with no
login session have. `SecPKCS12Import` was filing the identity into the default keychain, so the bundle
decoded and then failed with an undocumented `OSStatus -26276`; the import is now memory-only
(`kSecImportToMemoryOnly`), which also stops it writing a copy of the caller's private key into their
login keychain on a host where that used to "work". The failure text names its cause rather than blaming
the passphrase for every status, and `Swift/check-pkcs12-keychain-free.sh` makes the keychain-free
invariant a gate by running the PKCS#12 suites against a locked default keychain. The C99 library has no
code change and is rebuilt at the new number because the two always carry the same version. It follows
[1.5.1](https://github.com/Pummelchen/WebTransport/releases/tag/1.5.1) from `7b2923d`, the fix set that
had landed after 1.5.0; that release's own description is in this page's history.

Last reviewed: 18 September 2026. **Every table lists open work only.** A closed row is deleted from
its table rather than annotated, so the repository carries no entry for finished work at all. Today
that is **no open rows at all**: `WT-262` closed with the memory-only import it asked for, and the C99
page has been empty since `WT-260`. `WT-261` closed with the certificate check it asked for, and
`WT-85` with the release path it asked for: a session now hands its QUIC connection back the moment its
peer closes the session, so a clean close ends the connection on both sides instead of leaving it to
the idle timeout.

## How to use these pages

These three pages are the **only** project tracker for the repository. If a second list of tasks
ever appears elsewhere, these win and the other one should be folded in.

- **Where a row goes.** A row lives on the page of the library it is about. A row about neither
  library on its own — the interop host, a release — lives on this page, in *Repository-wide work*.
- **Numbering.** Every item has a stable reference that never changes once assigned, so a commit
  message, an issue, or a review comment can point at one row and stay correct.
  - `#N` — a GitHub issue number, where one exists.
  - `WT-N` — a tracker-local item with no issue yet. Work discovered while doing something else is
    recorded here first and filed as an issue later if it warrants one; the `WT-N` reference stays
    valid either way.
  - Numbers are never reused and never renumbered. A closed row keeps its number; nothing takes it.
- **A table lists open work only.** `open` is the status a live row carries, and a settled row is
  deleted from the table rather than annotated. The `status` column therefore distinguishes the
  *kind* of open work where it helps (`open`, `open (XAIOS side)`), not finished from unfinished.
- **Where closed work is recorded.** Not here. A row that closes is deleted from its table, and what
  it was and how it closed is kept in (a) the git history of the page it left, and (b) the
  repository's git history. The audits' working material — their ledgers, per-area findings and
  reports — is not kept in the tree, so a later audit reads the code rather than a finished pass:
  `git log --all --diff-filter=D -- AUDIT` finds it, and the closure commits are named in
  that release's notes. Keeping a narrative of finished work on these pages is how a live row gets missed.
- **Unknown problems belong here too.** Anything noted but not understood — a suspicion that could
  not be reproduced, a behaviour that looks wrong but has no trigger yet — gets a row and a number.
  A suspicion recorded is cheap; a suspicion forgotten is re-discovered later at full cost.
- Severity follows the repository label scheme: **P0** blocks a release or breaks core
  functionality or creates a security risk, **P1** is required for MVP or release readiness,
  **P2** is important but not blocking, **P3** is polish or hardening.
- **The wiki has no CI**, so these are conventions rather than checked invariants.

## Repository-wide work

| Ref | Status | Severity | Area | Item | Notes |
| --- | --- | --- | --- | --- | --- |

Nothing else on this page is open.

`WT-196`, `WT-254` and `WT-255` closed in `3de080b`. The erlang failure was a stale image rather than a
trust or certificate problem: `read_cert_and_key/2` keeps only the first certificate in the PEM and
`quic_h3:build_server_quic_opts/1` merges the caller's `quic_opts` last, so the chain must ride inside
`quic_opts`, and the image on port 54007 was built before `C99/tests/interop/peer/patch-erlang-chain.py`
existed and served the leaf alone. Rebuilt from the patched source, all five published ports verify, and
the re-run is **7 of 7**, every proof on its first attempt, all under `--trust system` across five
implementations (`C99/out/vps-interop/summary.json`: `passedProofCount` 7, `requiredProofCount` 7,
`allPassed` true, `failedProofs` empty). The same commit makes the environment reproducible from the
repository: `C99/tests/interop/deploy-vps-peers.sh` builds and starts the five endpoints,
`C99/tests/interop/reset-vps-peers.sh` is the real `WEBTRANSPORT_VPS_INTEROP_RESET`,
`C99/tests/interop/sync-vps-peer-certificates.sh` with
`C99/tests/interop/vps/cron.d/webtransport-interop-certificates` is the renewal sync (it compares Caddy's
store with the two copies the peers read, refuses a mismatched cert/key and restarts the ten peers only
on change -- proved live), and `C99/tests/interop/vps/caddy/webtransport-interop.caddy` is the Caddy
site block that makes the certificate renewable, byte-identical to the host's (md5
`2025893243c4bf0c9b26cf797f1af1b7`).
