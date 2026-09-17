# Project Tracker — C99

The work list for the **portable C99 library** under `C99/`. This is the oldest part of the
tracker: its `WT-` numbering is the C99 plan's. The Swift package has
[[its own tracker|Project-Tracker-Swift]], and the repository-wide row and the conventions —
numbering, severity, where closed work is recorded — are on [[the tracker|Project-Tracker]].

This page lists **open work only**. A row that closes is deleted from the table; its number is
never reused and the row's text stays in this page's git history. What the C99 tree is and what it
has finished is in `C99/README.md`, `C99/IMPLEMENTATION_PLAN.md`, `C99/docs/COMPLIANCE-MATRIX.md`
and the releases — not here.

## Open work

| Ref | Status | Severity | Area | Item | Notes |
| --- | --- | --- | --- | --- | --- |
| WT-39 | open (XAIOS side) | P2 | c99, transport | `NETWORK_MAX_LISTENERS` is 16 and one row serves both TCP and UDP, so sixteen concurrent endpoints of either kind exhausts it. `WT-35` made every datagram socket register one, which is what makes this reachable without anything asking for it. | **New, found while implementing WT-35 on the XAIOS side** (`webtransport` branch, commit `4ddd7d8`). The registration path logs `network: UDP listener registry full` and returns void, so a socket that is refused a row is left with no reply path and no error to the caller. QUIC's own connection counts are bounded well below sixteen in the current design, so nothing here reaches it; it is recorded because the limit is now on a path that did not ask for it. The fix belongs to XAIOS, not to this repository. |
| WT-153 | open | P2 | c99, interop | The C99 **server** direction is proven against one independent implementation rather than a matrix: the client direction covers every peer this repository can start, and the Phase 11 proofs are client-side. | Recorded while the interop work was closed. The container matrix and the Phase 11 proofs are the client direction; `pywebtransport`'s own client is the one peer that completes a session against `wt-server-c99`. Closing it needs a second independent server-side peer — which also depends on `WT-196`. |
| WT-223 | open | P2 | c99, ci, freebsd | No CI job runs the C99 suite on FreeBSD. The platform is measured by hand (the whole suite on a real FreeBSD 15.1 kernel), so a FreeBSD-only regression cannot fail a pull request. | The plan's Phase 12 names FreeBSD as a required leg and the GitHub runners do not provide one. `WT-134` closed the portability work and measured the platform; what is missing is the job. `WT-201` is the harness dependency the first FreeBSD pass found. |
| WT-253 | open | P2 | c99, release, scripts | `C99/platform/macos26/compile-dylib.sh` installs into `C99/out/macos26/{build-install,install}` without clearing them, so after a version bump the previous version's library is still there and the release archive ships both. | **Found while verifying the 1.5.0 dry run and fixed by hand for that release.** The first 1.5.0 dry-run archive contained `libwebtransport.1.4.0.dylib` *and* `libwebtransport.1.5.0.dylib` (618,971 bytes); clearing the directories and rebuilding produced only 1.5.0 (500,238 bytes). The defect is in the packaging script, not in the release it produced -- the published 1.5.0 archive is clean -- and the fix is for the script to clear its own install directory (or for the release script to). |


Nothing else on this page is open. `WT-252` was closed in `46beb14`: the CLI tools now advertise the three
flow-control settings and ignore flow-control capsules unless both sides did, which is what draft-16 section
5.1 requires -- and they kept the end-to-end grant coverage rather than being made correct by being made
useless. `WT-251` was closed in `2cfe521`: it asked what consumes the peer's
HTTP/3 SETTINGS payload, the investigation showed the tools deliberately never negotiate session flow
control (draft-16 section 5.1 requires it only for a connection shared by several sessions, and they
serve one), and the probe that question prompted found the real defect next to it -- a received SETTINGS
payload was never validated, so a duplicate identifier was accepted where RFC 9114 section 7.2.4 makes it
H3_SETTINGS_ERROR. The control machine validates it now.
