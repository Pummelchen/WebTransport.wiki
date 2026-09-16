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
| WT-153 | open | P2 | c99, interop | The C99 **server** direction is proven against one independent implementation rather than a matrix: the client direction covers every peer this repository can start, and the Phase 11 proofs are client-side. | Recorded while the interop work was closed. The container matrix and the seven Phase 11 proofs are the client direction; `pywebtransport`'s own client is the one peer that completes a session against `wt-server-c99`. Closing it needs a second independent server-side peer — which also depends on `WT-196`. |
| WT-223 | open | P2 | c99, ci, freebsd | No CI job runs the C99 suite on FreeBSD. The platform is measured by hand (the whole suite on a real FreeBSD 15.1 kernel), so a FreeBSD-only regression cannot fail a pull request. | The plan's Phase 12 names FreeBSD as a required leg and the GitHub runners do not provide one. `WT-134` closed the portability work and measured the platform; what is missing is the job. `WT-201` is the harness dependency the first FreeBSD pass found. |
| WT-251 | open | P3 | c99, http3, settings | **Unfinished, filed** (third-pass audit): what, if anything, consumes the peer's HTTP/3 SETTINGS payload in the shipped tools. | The audit's grep for `wt_http3_settings_parse` / `WT_HTTP3_SETTING_` over `C99/apps/support` and `C99/src/http3/driver.c` returns nothing (re-verified this pass), and `apps/support/session_loop.c`'s `side_on_frame_payload` acts only on HEADERS, so the peer's `WT_INITIAL_MAX_DATA`/`WT_INITIAL_MAX_STREAMS` settings may never reach `wt_session_flow_configure`. Flagged, not proven — it may be a resource-accounting gap or dead code, and it needs its own investigation before it is either. |

Nothing else on this page is open.
