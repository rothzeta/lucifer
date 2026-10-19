---
task: install-update-work-10
role: implementer
assignment: docs/coordination/install-update/assignments/release-fix-v1.md
status: needs-decision
outcome: "Package A implemented locally as commit 76737b0 (partial: Package B not applied, combined contention acceptance not done); new regression fails on unfixed code and passes on the fix, but under overlapping diagnostic load the new regression itself failed in 2 of 10 runs with an uncaptured message, which must be explained before acceptance"
candidate_revision: 76737b0c43e5e888faf86704164ed4a71172a25b
tested_revision: 76737b0c43e5e888faf86704164ed4a71172a25b
base_revision: 41ab1c3732419a64e9bbd5888eabb6373756645c
artifacts:
  - docs/coordination/install-update/assignments/release-fix-v1.md
  - docs/coordination/install-update/reports/release-fix.md
  - Amp.Nfc/Mpv.cs
  - Amp.Nfc.Tests/MpvTests.cs
  - Amp.Nfc.Tests/AlbumPlaybackTests.cs
  - branch ruach/lucifer-publish
verification:
  - "Regression first: Concurrent_dispose_returns_to_every_caller_only_after_the_child_and_socket_are_released on unfixed code, pinned to 1 core, 3 of 3 runs failed (child still alive in rounds 0 and 2, socket still present in round 0)"
  - "After fix, same pinned filter, 5 of 5 passed (2-3 s each)"
  - "Build 0 errors; unloaded full dotnet test once: Passed 409 of 409 (11 s). The 3 unloaded passes required by the assignment are not complete (deferred to combined A+B per Coordinator)"
  - "DIAGNOSTIC ONLY (not acceptance; 2 own busy loops on cores 0,1, 10 full-suite runs, overlapping Architect load and a possible Architect cleanup of busy loops): 4 of 10 clean; failures were Transport_is_serialized_with_album_replacement x2 (runs 1 and 5), Concurrent_dispose regression x2 (runs 2 and 3), plus single unrelated tests Previous_within_three_seconds, Invalid_or_unmapped_tag, A_missing_input_device, Replacing_a_paused_A. Pending_work_that_ignores_cancellation and Stop_while_mpv_never_answers did not fail in these 10 runs"
  - "Failure messages and lines of the diagnostic runs were not captured (output filtered to FAIL lines); the load PIDs were not recorded separately. After the run, ps showed no leftover busy loop or dotnet test process"
review: not-run
discoveries:
  - "Fix: Dispose now sets _disposed under _gate, then takes a dedicated _teardown lock; the first caller tears down (child kill bounded by existing WaitForExit(2000)), concurrent callers block until it finishes, a re-entering thread returns. No caller holds _gate while waiting on _teardown; Dispose is not called under _gate anywhere"
  - "Transport_is_serialized now has Reply 5 s and an Applied assertion, but still failed twice under the overlapping diagnostic load; cause unknown (possibly the test's 2 s midway wait or the 100 ms delay assertion on a starved machine, or overload of other rig timeouts which stay at 300 ms). Needs the captured message in a clean run before any further change"
  - "The new regression uses Fast (300 ms) timeouts for StartAsync in a loop of 50 rounds; its two diagnostic failures may be a start/connect deadline under load rather than the product; the message was not captured. If so the test needs a larger Connect/StartStream margin in the test only"
  - "Package B (PlaySession, Stop_while) untouched as instructed"
blockers:
  - "Final combined A+B contention run must follow Architect's all-load-reaped notice, with own tracked load PIDs, capturing failure messages, before acceptance"
  - "Open: explain the regression and Transport_is_serialized diagnostic failures under load"
---

# WORK-10 Package A (partial)

Local commit 76737b0 on ruach/lucifer-publish (base 41ab1c3). Scope: Mpv.cs Dispose, one new MpvTests test, Transport_is_serialized_with_album_replacement (5 s reply, Applied assertion). No assertion removed or loosened; PlaySession.cs and Stop_while untouched. No remote action, tag, install or cleanup.

Deployment suites were not run (deferred to the combined revision). Publication limits as in release-recovery-plan.md (D1, D2 still open); no acceptance is inferred.
