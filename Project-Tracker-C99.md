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
| WT-39 | open (XAIOS side) | P3 | c99, transport | `NETWORK_MAX_LISTENERS` is 16 and one row serves both TCP and UDP, so sixteen concurrent endpoints of either kind exhausts it. `WT-35` made every datagram socket register one, which is what makes this reachable without anything asking for it. | **New, found while implementing WT-35 on the XAIOS side** (commit `4ddd7d8`, now on `main`; the `webtransport` branch this row named is gone). The ceiling is still one 16-row table shared by TCP and UDP, reached by every datagram socket `WT-35` registers. What is no longer true is the silent half: the registration path now returns `XAIOS_ERR_NO_MEMORY` and logs `network: UDP listener registry full` when the rows are taken, and the caller propagates it (B-78; `kernel/runtime/network_stack.c:2784` and `:2811`, `kernel/user/syscall.c:2056`), so a socket refused a row fails its open rather than being left with no reply path and no error. QUIC's own connection counts are bounded well below sixteen in the current design, so nothing here reaches it, which is why this is P3 rather than P2. The fix belongs to XAIOS, not to this repository. |
| WT-153 | open | P2 | c99, interop | The C99 **server** direction is proven against one independent implementation rather than a matrix: the client direction covers every peer this repository can start, and the Phase 11 proofs are client-side. | Recorded while the interop work was closed. The container matrix and the Phase 11 proofs are the client direction; `pywebtransport`'s own client is the one peer that completes a session against `wt-server-c99`. Closing it needs a second independent server-side peer — which also depends on `WT-196`. |


Nothing else on this page is open. Three rows closed since the review, each with evidence
rather than a promise: `WT-223` (a FreeBSD CI job) in `317e8a6` -- the leg boots FreeBSD in a
VM and is green in run 35172161273, so a FreeBSD-only regression can now fail a pull request;
`WT-253` (the packaging scripts never cleared their install directory, so a version bump could
ship the previous library) in `bdd4989`, reproduced first with a planted 1.4.0 dylib; and
`WT-256` (the plan's Definition-of-Done audit was stale while `score-matrix.sh` printed it as
current) also in `bdd4989`, which now reads 37 of 38 draft-16 requirements and 7 of 9 criteria
met with the interop criterion scored `partial` at 5 of 7 proofs. `WT-252` was closed in `46beb14`: the CLI tools now advertise the three
flow-control settings and ignore flow-control capsules unless both sides did, which is what draft-16 section
5.1 requires -- and they kept the end-to-end grant coverage rather than being made correct by being made
useless. `WT-251` was closed in `2cfe521`: it asked what consumes the peer's
HTTP/3 SETTINGS payload, the investigation showed the tools deliberately never negotiate session flow
control (draft-16 section 5.1 requires it only for a connection shared by several sessions, and they
serve one), and the probe that question prompted found the real defect next to it -- a received SETTINGS
payload was never validated, so a duplicate identifier was accepted where RFC 9114 section 7.2.4 makes it
H3_SETTINGS_ERROR. The control machine validates it now.
