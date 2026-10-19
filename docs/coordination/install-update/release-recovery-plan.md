# Release recovery plan: v0.1.0 test failures (WORK-09)

Inspected source: tag `v0.1.0`, which peels to `91c264d`. Product, test and workflow paths are identical at `c6bc076`. Evidence: release run 39337214259 (attempts 1 and 2), tag ci run 39337214285, master ci run 39337191858, and local reproduction on .NET SDK 10.0.110 with 10 cores, using bounded contention runs that were cleaned up afterwards.

## Diagnosis

### F1: production race, shutdown overrun reports release before resources are released (verified)

The test `PlaySessionTests.Pending_work_that_ignores_cancellation_is_abandoned_at_the_deadline_with_a_failure` failed in 3 of 4 CI runs. It failed at line 262 (the child is still alive) in release attempt 1, and at line 263 (the socket file still exists) in release attempt 2 and in tag ci.

What happens:

1. `PlaySession.RunAsync` waits `ShutdownTimeout` for the run. When that expires, it calls `hooks.RunAll()` (which calls `mpv.Dispose()`) and throws `ShutdownTimeoutException("…released owned resources")`.
2. In parallel, the `finally` block in `RunCoreAsync` waits for the controller to become idle, using the same `ShutdownTimeout`. When that wait times out, it leaves the `using var mpv` scope, which also calls `mpv.Dispose()`.
3. Both deadlines start within milliseconds of the stop and expire together.
4. `Mpv.Dispose()` (`Amp.Nfc/Mpv.cs:144`) is idempotent but does not wait. The first caller sets `_disposed` and then kills the child (`Kill` + `WaitForExit(2000)`) and deletes the socket. A concurrent second caller sees `_disposed` and returns at once.
5. When the inner path's dispose starts first, the outer path's `RunAll` returns immediately and throws. The test then observes the child still alive, or the socket not yet deleted.

This contradicts the README contract: "if it overruns, owned resources are released anyway and the process exits 1". In production the process can exit while teardown is still in flight. The `SIGKILL` has usually been sent already, and `KillMode=mixed` cleans up the rest. However, the stale socket can remain, and the statement in the exception message is false. The test's assertions are correct. The product is wrong.

Local reproduction on unchanged code:

- Full suite pinned to 2 cores with 2 busy loops: this test failed in 2 of 6 runs (line 262).
- One core with 4 busy loops: it failed in 6 of 6 runs where it ran (lines 262 and 263).
- No load: the full suite passes (408 of 408).

### F2: test synchronization margin, AlbumPlayback transport serialization (verified by code; CI symptom matches)

The test `AlbumPlaybackTests.Transport_is_serialized_with_album_replacement` failed once, in release attempt 1, at line 582 (`pauseTrue > lastLoad`).

What happens:

1. The rig's `Fast` timeouts set `Reply = 300 ms`.
2. The test deliberately holds the `tB2` loadfile reply. It waits for `midway`, then `Task.Delay(100)`, then `go`.
3. On a loaded runner, the stall plus scheduling exceeds 300 ms. The reply deadline then turns the replacement into `AlbumIncomplete`, and the status becomes Failed.
4. The queued `Pause` sees Failed and returns `Ignored`, which is correct product policy (`Mpv.TransportAsync`). Because no `pause true` is ever sent, the assertion fails.

The production reply deadline is 5 s (`MpvTimeouts.Default`). This is a margin problem in the test, not a product defect.

Limitation: the one-core local stress could not isolate this case. Under that load the rig's own setup (`PlayA`, line 212) also missed the 300 ms deadline, which is a different symptom from CI. The diagnosis rests on code reading plus the 716 ms CI duration.

### F3: latent sibling flake, not seen in CI (verified failure; mechanism partly hypothesis)

The test `PlaySessionTests.Stop_while_mpv_never_answers_an_ipc_command_exits_by_the_deadline_and_cleans_up` failed locally under contention: 1 of 6 runs on 2 cores, and 4 of 15 on one core. Each failure was `ShutdownTimeoutException` after 3 s at line 217. Unloaded, it passes in about 160 ms.

- Verified: when the unanswered `loadfile` is actually in flight, nothing cancels it. The commit sends with `CancellationToken.None` and a 30 s reply deadline, and shutdown waits for the controller before it disposes mpv. The run therefore overruns, so the test's expectation (graceful return in under 3 s) cannot be met in its named scenario.
- Hypothesis (not instrumented): the fast pass happens because `loading.TrySetResult()` resumes the test inline, and `stop.Cancel()` runs before `LoadAlbumAsync` reaches its generation check. If so, the test usually does not exercise "never answers" at all.

Fixing F3 properly is a behaviour decision (see D2), not a timing tweak.

### Not the cause

- Master ci 39337191858 passed on the same commit, so this is timing, not a source difference.
- No xUnit or runsettings configuration exists (defaults; classes run in parallel). Lowering parallelism would only hide F1, so it is not proposed.
- The runner image was ubuntu-24.04 20261012.334 for all runs.

## Can v0.1.0 be completed without moving its tag?

No, not with honest verification.

- `release.yml` checks out `refs/tags/$TAG` and runs `dotnet test` on that tree, both on a push and on a `workflow_dispatch`.
- A fix on master therefore never reaches a v0.1.0 build.
- Dispatching v0.1.0 again tests the same code that contains F1. A green run would be retry-until-green, and the release would ship a known contract defect.
- A workflow change that skipped, quarantined or retried tests, or tested master's tree but released the tag, would bypass the gate. It is rejected.

The F1 fix is a product change, so a new commit is required. Releasing that commit needs either a new version or permission to move the tag.

## Owner decisions required

- **D1 (owner, blocks publication only):** "The tagged v0.1.0 code has a shutdown-cleanup race that makes its release tests fail; the fix needs a new commit. Should the fixed code be released as v0.1.1, with the unreleased v0.1.0 tag left as it is, or do you authorize moving tag v0.1.0 to the fixed commit?"
  - Recommendation: v0.1.1. It keeps tags immutable, and v0.1.0 has no release or assets, so no installer can resolve it. Moving the tag is technically possible but is explicitly not authorized today.
  - Either answer also needs confirmation that pushing the reviewed fix to master is covered: the current authorization names the "already reviewed install/update correction" and v0.1.0 only.
- **D2 (Coordinator scope, owner if product behaviour changes):** F3. Choose one:
  - (a) Product: on stop, release the mpv connection so an unanswered IPC command fails fast and the stop is graceful (exit 0) within the deadline. This matches the README wording "cancels pending album work, closes … mpv IPC … exits 0".
  - (b) Accept the overrun (exit 1) as correct when mpv never answers, and change the test's expected outcome. This is a change of acceptance and needs explicit approval.

  Package A does not depend on D2. Until D2 is settled, F3 is a known residual risk to the release gate. It was 0 of 4 in CI, but it is reproducible under contention.

## Packages

### Package A: F1 product fix and F2 test margin (ready now; implementation and review only, no publication)

- **Base:** `master` at `91c264d`, which is the same tree as the tag. Use a new branch.
- **Owned files:**
  - `Amp.Nfc/Mpv.cs`: `Dispose` only.
  - `Amp.Nfc.Tests/MpvTests.cs`: one new regression test.
  - `Amp.Nfc.Tests/AlbumPlaybackTests.cs`: `Transport_is_serialized_with_album_replacement` only.
- **Protected:** everything else, including `PlaySession.cs`, workflows and deploy scripts.
- **Design for F1:**
  - Make `Mpv.Dispose` wait for completion. A concurrent caller must return only after teardown has finished.
  - Minimal form: run the whole body under a dedicated teardown lock (not `_gate`), and keep the `_disposed` flag under `_gate` for the existing readers.
  - Teardown is bounded by `WaitForExit(2000)`. No caller holds `_gate` while calling `Dispose`, so there is no lock-order inversion.
  - No change to the deadlines in `PlaySession`.
- **Design for F2:**
  - Build this test's rig with `timeouts: Fast with { Reply = TimeSpan.FromSeconds(5) }`, the production default. The deliberate stall then tests serialization instead of the reply deadline.
  - Keep every assertion.
  - Add `Assert.Equal(TransportOutcome.Applied, await transport)`. This strengthens the test and makes the failure self-explaining.
- **Regression first:**
  - Add a test in `MpvTests`: start an owned `Mpv` with a fake child, release two threads through a `Barrier` into `Dispose`, and have each caller assert, right after its own `Dispose` returns, that the child is not alive and the socket file is gone. Loop it about 50 times within one test, bounded at 30 s.
  - Show that it fails on unfixed code, or record its failure rate. In addition, the `Pending_work…` contention loop below must fail at least once before the fix.
- **Dependencies:** none. Package B, if approved, touches different files (or `PlaySession.cs`) and integrates after A.

Verification (worktree root; reap load with a trap):

```sh
dotnet build && dotnet test                          # 3 runs, each 408+1 passed
deploy/test-lucifer-maint.sh && deploy/test-lucifer-install.sh && deploy/test-lucifer-bootstrap.sh
# contention, before fix (expect Pending_work failures) and after fix (expect none):
hogs(){ for i in 1 2; do taskset -c 0,1 sh -c 'while :; do :; done' & done; }
trap 'kill $(jobs -p) 2>/dev/null' EXIT; hogs
for i in $(seq 1 10); do taskset -c 0,1 dotnet test --no-build 2>&1 | grep -E '\[FAIL\]|Passed!|Failed!'; done
```

**Observable acceptance:**

- 0 failures of `Pending_work…`, `Transport_is_serialized…` and the new test in 10 contended runs, and the full suite passes 3 of 3 unloaded.
- Any `Stop_while…` failure is reported as F3, not retried away.
- No existing assertion is removed or loosened.
- The diff is confined to the owned files.

**Review:** an independent Reviewer checks the combined revision: the Dispose concurrency (deadlock and reentrancy), the README shutdown contract, the before and after contention evidence, and that no assertion was weakened.

### Package B: F3 (not ready; needs D2)

- With D2(a): put `PlaySession.cs` and `Stop_while…` in scope.
  - Make the test exercise the stall deterministically: wait until `p.Requests` contains `loadfile` before stopping, so the test fails first.
  - Then, on stop, dispose or close the mpv connection before or while waiting for the controller to go idle, so pending IPC fails with `ConnectionClosed`.
- With D2(b): edit the test expectation only, with the approval recorded.

## Publication path (after A, plus B or an accepted residual, plus review)

1. Merge the reviewed fix to master. This needs the D1 confirmation.
2. Wait for master ci to go green on the fix commit. One green run is a gate, not proof of stability.
3. Under D1:
   - v0.1.1: create an annotated tag on the reviewed commit and push it, which triggers `release.yml`.
   - Tag move (only if authorized): use the explicitly authorized procedure.
4. Each failure of the release Test step is a new defect report, not a retry.
5. Then run the outstanding WORK-08 live checks: assets, checksums, latest and explicit-tag installs, bootstrap.
6. Escalate after at most two failed fix/review cycles.

## Copyable Implementer assignment (Package A)

```markdown
# Assignment WORK-10 release-fix-v1 (role: implementer)
Task/work: install-update / WORK-10. Workspace: new worktree, new branch ruach/lucifer-release-fix (check unused), base master@91c264d80208242f304e3b1ab496921a8efb81cc.
Outcome: shutdown overrun never reports before owned mpv resources are released, and the transport-serialization test no longer depends on a 300 ms reply deadline.
Context: docs/coordination/install-update/release-recovery-plan.md (F1, F2, Package A); README.md graceful-stop paragraph (`play` stops gracefully on SIGTERM …).
Scope: Amp.Nfc/Mpv.cs (Dispose only); Amp.Nfc.Tests/MpvTests.cs (one new concurrent-dispose regression test); Amp.Nfc.Tests/AlbumPlaybackTests.cs (Transport_is_serialized_with_album_replacement only: Reply 5 s rig and an added Applied assertion). Protected: all other files, including PlaySession.cs, workflows, deploy/, docs/coordination reports.
Acceptance: concurrent Dispose callers each return only after the child is dead and the owned socket is removed; no existing assertion removed or loosened; 0 failures of Pending_work_that_ignores_cancellation…, Transport_is_serialized… and the new test across 10 runs pinned to 2 contended cores; full dotnet test passes 3/3 unloaded; deploy test scripts pass.
Verification: regression first (record failures on unfixed code), then the commands in the plan's Package A section; bound each dotnet test at 300 s; reap load processes with a trap; keep logs outside the repo. Report Stop_while_mpv_never_answers… failures as F3 evidence; do not retry until green and do not edit that test.
Restrictions: no push, tag, release, workflow dispatch, settings change, global install or host/Pi install; neutral commit identity, no AI trailers.
Scope changes: stop and justify in the report; the Coordinator decides.
Handoff: write docs/coordination/install-update/reports/release-fix.md with the ruach-handoff leading block (candidate/tested revisions), validate with --repo, commit this assignment unchanged with the report. Independent review follows on the combined revision.
```
