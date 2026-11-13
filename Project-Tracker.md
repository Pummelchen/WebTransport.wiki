# Project Tracker

Standard: [Task table standard](https://github.com/Pummelchen/WebTransport/blob/main/docs/task-table-standard.md).

## Tasks

| ID | Task | Type | Area | Size | Status | Owner | Next step |
| --- | --- | --- | --- | --- | --- | --- | --- |
| WT-268 | The wiki Home baseline table says "Release 1.6" while linking the 1.7 tag; every other page says 1.7 | Bug | Docs | S | Open | here | Change `1.6` to `1.7` on Home.md and push |
| WT-267 | The CTest count "97" and its "84 unit programs" breakdown are stale: `ctest -N` on the current tree registers 105 (92 unit + 12 app/CLI + 1 fuzz smoke), and the test lists have not changed since the 1.7 release | Bug | Docs | S | Open | here | Update C99/README.md and the four wiki pages (Home, Implementation-Status, Development-and-Testing, Release-and-Interoperability) to the measured 105; measured 13 Nov 2026 on macOS 26, `C99/out/verify/count` |
| WT-269 | Three headers under `C99/include/` are not installed (`webtransport/error.h`, `runtime/server_retry.h`, `quic/retry_token.h`); no installed header includes them, so consumers are unaffected, but the intent is undocumented | Investigation | C99 API | S | Open | here | Decide install-or-document: either add them to `WT_PUBLIC_HEADERS` or state in Repository-Guide why they stay internal |
| WT-270 | The IETF published draft-ietf-webtrans-http3-17 (2 Nov 2026, WG Last Call, no RFC yet): the final-version SETTINGS_WT_ENABLED codepoint moved 0x2c7cf000 -> 0x20b8933b, draft negotiation was reworked (servers ignore client SETTINGS_WT_ENABLED except for draft selection), 0-RTT settings retention rules changed, and RESET_STREAM_AT forwarding gained normative text; both libraries hardcode 0x2c7cf000 | Investigation | Protocol | M | Open | here | Read the -16 vs -17 diff against this checkout's behaviour and decide: adopt -17 now, or wait for the RFC (draft expires 6 May 2027); evidence: datatracker doc page + local diff in /Users/andreborchert/Downloads/webtrans-drafts |
