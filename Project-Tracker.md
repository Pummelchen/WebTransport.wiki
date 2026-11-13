# Project Tracker

Standard: [Task table standard](https://github.com/Pummelchen/WebTransport/blob/main/docs/task-table-standard.md).

## Tasks

| ID | Task | Type | Area | Size | Status | Owner | Next step |
| --- | --- | --- | --- | --- | --- | --- | --- |
| WT-273 | `draft-ietf-webtrans-http3-17` is in WG Last Call (expires 6 May 2027); when it publishes as an RFC, the tree's "final version" wording, `wt_protocol_draft()` / `WebTransportVersion.protocolDraft`, and the docs need the RFC's name and the RFC-editor removals re-read (§3.1's draft-only paragraph, §7.1) — the release-notes checksum block and 1.8's codepoints (`0x20b8933b`) are expected to survive unchanged | Improvement | Protocol | M | Parked | upstream | Revives when an RFC number is assigned and published; then diff the final RFC text against draft-17 (`/Users/andreborchert/Downloads/webtrans-drafts/` holds both texts), update the draft strings and the docs, and re-run the five-implementation matrix |
