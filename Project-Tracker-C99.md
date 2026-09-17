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
| WT-153 | open | P2 | c99, interop | The C99 **server** direction is proven against one independent implementation rather than a matrix: the client direction covers every peer this repository can start, and the Phase 11 proofs are client-side. | Recorded while the interop work was closed. The container matrix and the Phase 11 proofs are the client direction; `pywebtransport`'s own client is the one peer that completes a session against `wt-server-c99`. Closing it needs a second independent server-side peer; the client-side environment that `WT-196` blocked is fixed again (7 of 7, `3de080b`), so that is no longer a prerequisite. |


Nothing else on this page is open. Three rows closed since the review, each with evidence
rather than a promise: `WT-223` (a FreeBSD CI job) in `317e8a6` -- the leg boots FreeBSD in a
VM and is green in run 35172161273, so a FreeBSD-only regression can now fail a pull request;
`WT-253` (the packaging scripts never cleared their install directory, so a version bump could
ship the previous library) in `bdd4989`, reproduced first with a planted 1.4.0 dylib; and
`WT-256` (the plan's Definition-of-Done audit was stale while `score-matrix.sh` printed it as
current) also in `bdd4989`, which now reads 37 of 38 draft-16 requirements and 8 of 9 criteria
met, the interop criterion met again at 7 of 7 proofs (`WT-196`, closed in `3de080b`). `WT-252` was closed in `46beb14`: the CLI tools now advertise the three
flow-control settings and ignore flow-control capsules unless both sides did, which is what draft-16 section
5.1 requires -- and they kept the end-to-end grant coverage rather than being made correct by being made
useless. `WT-251` was closed in `2cfe521`: it asked what consumes the peer's
HTTP/3 SETTINGS payload, the investigation showed the tools deliberately never negotiate session flow
control (draft-16 section 5.1 requires it only for a connection shared by several sessions, and they
serve one), and the probe that question prompted found the real defect next to it -- a received SETTINGS
payload was never validated, so a duplicate identifier was accepted where RFC 9114 section 7.2.4 makes it
H3_SETTINGS_ERROR. The control machine validates it now.

`WT-39` is fixed on the XAIOS side and landed there as **`18a598c`**: TCP and UDP now have separate
listener pools (`kernel/runtime/network_stack_listener.h`: `NETWORK_MAX_TCP_LISTENERS` 16,
`NETWORK_MAX_UDP_LISTENERS` = `NETWORK_UDP_FLOWS` = 32, behind the module's existing flat slot index),
so neither protocol's ceiling spends the other's rows. What remained after B-78 fixed the silent half
was exactly that shared table. The gate that pins it, `tests/scripts/qemu-datagram-ephemeral-port-gate.py`,
failed on the old kernel -- "the kernel handed out 13 datagram sockets before refusing ... the two
protocols still share one listener table and whichever fills first is the other's ceiling" -- and passes
now: the kernel names 32 datagram sockets, refuses the next, and a TCP listener registers beside the full
datagram pool, with `/bin/netsocktest` asserting the same and a boot self-test driving both pools to the
bound and one past. `.bss` grows by 144 KiB exactly (the second pool); no kernel-user structure or
shared-memory layout moved, and both ABI gates pass. The first attempt was made against a checkout 174
commits behind, and the fix was re-applied to the current tree, where a refactor had moved the registry
into `network_stack_listener.c` and carried the defect with it.
