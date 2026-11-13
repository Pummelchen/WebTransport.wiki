# Project Tracker

Standard: [Task table standard](https://github.com/Pummelchen/WebTransport/blob/main/docs/task-table-standard.md).

## Tasks

| ID | Task | Type | Area | Size | Status | Owner | Next step |
| --- | --- | --- | --- | --- | --- | --- | --- |
| WT-272 | The scheduled soak has established no sessions in three consecutive CI runs (12 Nov, 13 Nov scheduled, 13 Nov dispatched on `main`): the server binds (`pid … on 127.0.0.1:54480`) and all 400 client attempts fail instantly — 400 attempts in ~330 ms, server threads flat at 5 — while the same script on the release machine passes 400/400 (`SOAK PASSED`, 13 Nov). The CI leak-watch is blind, and 1.8's soak evidence is the release machine's run, not CI's | Bug | CI / soak | M | Open | here | Make `Swift/run-soak.sh` print the client's per-attempt failure reason on a non-establishing run, dispatch once, and read the uniform instant error; if it is the macOS runner sandbox refusing the loopback QUIC pair, gate the job on a 1-session smoke first and report the soak as not-run (naming it) instead of an empty 400 |
| WT-273 | `draft-ietf-webtrans-http3-17` is in WG Last Call (expires 6 May 2027); when it publishes as an RFC, the tree's "final version" wording, `wt_protocol_draft()` / `WebTransportVersion.protocolDraft`, and the docs need the RFC's name and the RFC-editor removals re-read (§3.1's draft-only paragraph, §7.1) — the release-notes checksum block and 1.8's codepoints (`0x20b8933b`) are expected to survive unchanged | Improvement | Protocol | M | Parked | upstream | Revives when an RFC number is assigned and published; then diff the final RFC text against draft-17 (`/Users/andreborchert/Downloads/webtrans-drafts/` holds both texts), update the draft strings and the docs, and re-run the five-implementation matrix |
