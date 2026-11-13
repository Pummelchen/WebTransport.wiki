# Project Tracker

Standard: [Task table standard](https://github.com/Pummelchen/WebTransport/blob/main/docs/task-table-standard.md).

## Tasks

| ID | Task | Type | Area | Size | Status | Owner | Next step |
| --- | --- | --- | --- | --- | --- | --- | --- |
| WT-271 | The Swift CI Address Sanitizer job failed once on 750b04b with a fatal inside Apple's Network.framework overlay (`Network/Connection.swift:7427: Neither nw nor nwGroup is initialized`, in WebTransportNetworkRuntimeTests); no Swift file differs from the run that passed an hour earlier, the rerun passed on attempt 1 of 2, and the toolchain was the same Xcode 27.1 — an intermittent teardown/ASan interaction, not a code regression | Investigation | Swift CI | M | Open | here | Re-run the matrix when it next appears and capture which test was in flight at the fatal (the job log names only the binary); if it recurs on identical code, isolate the NetworkRuntimeTests case and open an Apple feedback with the ASan trace |
