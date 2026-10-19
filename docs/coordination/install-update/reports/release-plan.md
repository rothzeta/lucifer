---
task: install-update-work-09
role: architect
assignment: docs/coordination/install-update/assignments/release-plan-v1.md
status: needs-decision
outcome: "Diagnosed: one production shutdown race (Mpv.Dispose returns early to a concurrent caller, so ShutdownTimeoutException can report release before the mpv child/socket are released) plus one test reply-deadline margin. v0.1.0 cannot be honestly completed on its current tag; Package A fix is ready to implement and review, publication needs owner decision D1 (v0.1.1 vs tag move)"
candidate_revision: 91c264d80208242f304e3b1ab496921a8efb81cc
tested_revision: c6bc0764784427855483bd7dcaad9447954f6477
inspected_revision: v0.1.0
artifacts:
  - docs/coordination/install-update/release-recovery-plan.md
  - docs/coordination/install-update/reports/release-plan.md
  - docs/coordination/install-update/assignments/release-plan-v1.md
  - branch ruach/lucifer-release-plan
  - "https://github.com/rothzeta/lucifer/actions/runs/39337214259"
  - "https://github.com/rothzeta/lucifer/actions/runs/39337214285"
  - "https://github.com/rothzeta/lucifer/actions/runs/39337191858"
verification:
  - "git diff --quiet 91c264d c6bc076 -- Amp.Nfc Amp.Nfc.Tests .github deploy: identical; tests run locally at c6bc076 therefore exercise the tagged product"
  - "gh run view --log-failed (read-only) for 39337214259 attempts 1-2 and 39337214285, full log 39337191858: failures at PlaySessionTests.cs:262 (attempt 1), :263 (attempt 2, tag ci), AlbumPlaybackTests.cs:582 (attempt 1); master ci green; runner ubuntu-24.04 20261012.334"
  - "Local unloaded dotnet test: Passed 408/408"
  - "Local full suite pinned to 2 cores with 2 busy loops, 6 runs: Pending_work_that_ignores_cancellation failed 2/6 (line 262); Stop_while_mpv_never_answers failed 1/6 (ShutdownTimeoutException 3s, line 217)"
  - "Local 3-test filter on 1 core with 4 busy loops, 15 runs (bounded, then stopped per Coordinator guidance): Pending_work failed 6 (lines 262/263), Stop_while 4 (line 217), Transport_is_serialized 15 but at rig setup PlayA line 212 (overload artifact, not the CI symptom)"
  - "Load processes reaped and no /tmp/ls-* or /tmp/lp-* test dirs left; no tracked product/test/workflow file modified; no remote mutation"
review: not-run
discoveries:
  - "F1 production defect: Mpv.Dispose (Amp.Nfc/Mpv.cs:144) is non-waiting idempotent; PlaySession inner WhenIdle wait and outer backstop share ShutdownTimeout, so the outer RunAll can throw 'released owned resources' while the inner using-dispose is still killing the child/deleting the socket. Violates README overrun contract; test assertions are correct"
  - "F2 test margin: Transport_is_serialized uses rig Reply 300 ms while deliberately stalling a reply >=100 ms plus scheduling; on overrun the replacement fails, Pause is correctly Ignored and pauseTrue is never sent"
  - "F3 latent: Stop_while_mpv_never_answers cannot meet its graceful <3 s expectation when the unanswered loadfile is really in flight (sent with CancellationToken.None, 30 s reply; shutdown waits for idle before disposing mpv). Why it normally passes in ~160 ms (stop before the generation check) is a hypothesis, not instrumented"
  - "release.yml checks out refs/tags/$TAG for push and dispatch, so master fixes cannot reach a v0.1.0 build; re-dispatching v0.1.0 would be retry-until-green on code with F1"
  - "Exit code on overrun is nondeterministic (inner path returns normally -> exit 0, outer throws -> exit 1); recorded, not in Package A scope"
blockers:
  - "D1 owner decision: release the fixed code as v0.1.1 (recommended; v0.1.0 tag left unreleased) or authorize moving tag v0.1.0; plus confirmation that pushing the reviewed fix to master is covered"
  - "D2 decision for F3 (Package B): make stop close mpv IPC so unanswered commands end gracefully (product change) or accept overrun exit 1 and change the test expectation (acceptance change); until settled F3 is a residual release-gate risk"
---

# WORK-09 release recovery design

The full diagnosis, packages, the verification commands and the copyable WORK-10 Implementer assignment are in [release-recovery-plan.md](../release-recovery-plan.md).

- **Diagnosis.**
  - The CI deadline failures come from a real production race: `Mpv.Dispose` lets a second, concurrent caller return before teardown has finished. This is a product defect, not only runner contention, though load makes it visible.
  - The serialization failure is a test margin issue: the test stalls a reply while its rig allows only 300 ms for replies.
- **Recovery.**
  - Package A changes `Mpv.Dispose` so a concurrent caller waits for teardown to finish, and gives the one AlbumPlayback test a 5 s reply deadline with a stronger assertion.
  - A regression test comes first, and the gate is 10 runs under contention.
  - Independent review follows.
  - Package A is ready under the current scope; publication is not.
- **Tag.** v0.1.0 cannot be completed honestly without changing its tag, because the release job tests the tagged tree. The version or tag choice is the owner's (D1). F3 needs D2.

Inspected source: the `v0.1.0` tag (`91c264d`), which matches `c6bc076` for every product, test and workflow path. This report is committed afterwards, in an evidence-only commit.
