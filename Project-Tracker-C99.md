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

| WT-252 | open | P3 | c99, apps, http3 | The CLI tools apply flow-control capsules with no negotiation gate: `wt_capsule_stream_apply_flow` applies `WT_MAX_DATA`/`WT_MAX_STREAMS`/`WT_*_BLOCKED` unconditionally, while draft-ietf-webtrans-http3-16 section 5.1 says an endpoint that did not negotiate flow control **MUST ignore** them, and `wt_webtransport_settings_apply` advertises none of the three. The library API gates this correctly (`src/api/session.c` on `flow_enabled`); the tools do not. | **Filed by the `WT-251` investigation** (`2cfe521` records the verdict). The tool keeps no negotiation state, so closing it needs a decision: **(1)** gate the capsules *and* advertise the three flow settings, which keeps `scenario_capsules.c`'s grant test meaningful but changes the wire and the shared settings helper; or **(2)** gate only, which is exactly section 5.1 but requires inverting that scenario and loses the only end-to-end coverage of grant application, leaving the CLI's `peer_max_data_set` unset. Recorded rather than guessed: which of the two is right depends on whether the tools are meant to exercise flow control at all. |

Nothing else on this page is open. `WT-251` was closed in `2cfe521`: it asked what consumes the peer's
HTTP/3 SETTINGS payload, the investigation showed the tools deliberately never negotiate session flow
control (draft-16 section 5.1 requires it only for a connection shared by several sessions, and they
serve one), and the probe that question prompted found the real defect next to it -- a received SETTINGS
payload was never validated, so a duplicate identifier was accepted where RFC 9114 section 7.2.4 makes it
H3_SETTINGS_ERROR. The control machine validates it now.
