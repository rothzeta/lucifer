---
task: install-update-work-09b
role: architect
assignment: docs/coordination/install-update/assignments/release-plan-v2.md
status: complete
outcome: "Package B designed under D2(a): stop the controller, then dispose mpv before the idle wait so an in-flight command fails fast; the test is made to hold an unanswered loadfile at stop without changing any assertion. Ready for an Implementer after or alongside Package A; publication still awaits owner decision D1"
candidate_revision: 91c264d80208242f304e3b1ab496921a8efb81cc
inspected_revision: v0.1.0
baseline: 41ab1c3732419a64e9bbd5888eabb6373756645c
artifacts:
  - docs/coordination/install-update/release-stop-plan.md
  - docs/coordination/install-update/reports/release-plan-v2.md
  - docs/coordination/install-update/assignments/release-plan-v2.md
  - docs/coordination/install-update/release-recovery-plan.md
  - branch ruach/lucifer-release-plan
verification:
  - "Branch realigned to the Coordinator-recorded report commit 41ab1c3 (git diff 41ab1c3 0a6f26c empty; 0a6f26c was an identity-only amend of the same files); v1 plan and report unchanged"
  - "Design evidence only, in a scratch git-archive copy of 91c264d (not a deliverable): deterministic test synchronization on the unchanged product failed 3/3 with ShutdownTimeoutException at 3 s"
  - "Same scratch copy with the stop-then-dispose ordering: target test passed 3/3 (~200 ms); full suite passed 408/408 in 2/2 runs"
  - "Scratch contention, PlaySessionTests class pinned to 2 cores with 2 busy loops, 5 runs: Stop_while and Pending_work 0 failures; A_missing_input_device failed 3 (line 529), Controls_run failed 2 (line 498)"
  - "No tracked product, test or workflow file was modified; no remote action. The scratch prototype copy was deleted after the runs"
review: not-run
discoveries:
  - "Stop_while normally passes without sending loadfile at all; once the command is really in flight the unchanged product overruns deterministically, which confirms the F3 mechanism"
  - "Mpv.Dispose already fails pending replies, and reply continuations run asynchronously; calling controller.Stop() first keeps the closed-connection failure silent (stale generation), so there is no new lock or API"
  - "The scratch contention failures at PlaySessionTests.cs lines 529 and 498 are assertions made before stop.Cancel(), so by code reading the change cannot reach them; they were absent in 6 earlier full-suite contention runs on the base, so whether they come from the base is unresolved. The assignment requires a like-for-like base-vs-fix comparison"
  - "Cleanup incident (unsafe pattern, now stopped): after the scratch contention run I killed processes by command-line match, not by recorded PID. The victims printed by that command were PID 2131248 and PID 2131249, both 'sh -c while :; do :; done'. Ownership is not confirmed: my script started two processes with that exact command line but did not record their PIDs, and a later pgrep matched 5 processes, so another worker's load generator may share the pattern. Any WORK-10 contention evidence collected around then may have been disturbed and should be re-run"
  - "Earlier, in the WORK-09 v1 session, cleanup also used pattern kills: a pkill -f of the same pattern, which ended its own shell with exit 144, and an xargs kill whose victims were not printed. That was before Package A was assigned, but ownership of any victims cannot be proven either"
  - "Load generators must record their own PIDs ($!) and kill exactly those, never using global ps/pgrep/pkill patterns. Five /tmp/ls-* or /tmp/lp-* test directories now exist from other runs and were left untouched"
blockers:
  - "D1 owner decision (v0.1.1 versus moving tag v0.1.0, plus master push coverage) still gates publication; it does not gate Packages A and B"
---

# WORK-09b graceful-stop design

The design, safety ordering, verification and the copyable WORK-11 Implementer assignment are in [release-stop-plan.md](../release-stop-plan.md). Package B is ready under D2(a).

- **Owned files.** `PlaySession.cs` (the `finally` block only) and one test's synchronization. Both are disjoint from Package A.
- **Integration.** B integrates after A. A and B are verified and independently reviewed together on the combined revision.
- **Escalation.** Escalate if the fix needs `Mpv*.cs` or `SelectionController.cs`, a changed timeout or assertion, or if it does worse than the base under contention.

All the scratch runs were design evidence only. The Implementer owns the code, the regressions and the verification.
