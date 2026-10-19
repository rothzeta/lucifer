# Package B design: graceful stop with an mpv command in flight (WORK-09b)

This design follows Coordinator disposition D2(a). Keep the README graceful-stop contract and every assertion in `Stop_while_mpv_never_answers_an_ipc_command_exits_by_the_deadline_and_cleans_up`. The original [release-recovery-plan.md](release-recovery-plan.md) (F1–F3, Package A, D1) still stands. This document replaces only its "Package B" section.

- Inspected source: `v0.1.0` (`91c264d`).
- Design evidence: a scratch copy from `git archive 91c264d` in the session scratchpad. That copy is not a deliverable, not a branch, and not reviewed code.

## Facts

1. **The current test seldom exercises its own scenario.**
   - The applier sets `loading` and then calls `LoadAlbumAsync`, and the silent handler is installed after `WaitForPeer`.
   - A stop that reaches the generation check first never sends `loadfile`.
   - Evidence: under no load the test passes in about 160 ms.
2. **With the command really in flight, the product overruns.**
   - `ReplaceQueueAsync` sends with `CancellationToken.None`, and the reply deadline is 30 s in the test (5 s by default).
   - The `finally` block in `RunCoreAsync` waits for the controller to go idle before the `using var mpv` scope disposes mpv. Nothing fails the pending reply.
   - Evidence: in scratch, the deterministic test below failed 3 of 3 times with `ShutdownTimeoutException` after 3 s.
3. **`Mpv.Dispose` already fails all pending replies.** It cancels the read loop, closes the socket, calls `FailPending(ConnectionClosed)`, kills the owned child and deletes the owned socket.
   - Reply sources use `RunContinuationsAsynchronously`, so no caller's continuation runs inside `Dispose`.
   - After `_disposed` is set, `Update` and `Lose` raise no status events.
4. **Close-first ordering makes the test pass.** In scratch, the one-line ordering change below made the deterministic test pass 3 of 3 times (about 200 ms), and the full suite passed 408 of 408 in 2 of 2 runs.

## Design

### Test first

Change only `Stop_while_mpv_never_answers…`. Assertions and timeouts stay as they are.

- Replace `loading` with two `TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously)` signals: `handlerSet` and `received`.
- The applier's commit awaits `handlerSet.Task` before `mpv.LoadAlbumAsync(...)`.
- The test installs a handler that, for `loadfile`, sets `received` and returns `true`, meaning it deliberately does not reply. Every other request gets the default reply. The test then sets `handlerSet`.
- The test awaits `received.Task.WaitAsync(10 s)` before `stop.Cancel()`. The stop therefore always happens with an unanswered `loadfile` at the peer.
- The asynchronous continuations remove the inline-resume race described in Fact 1.
- On unchanged product code this must fail deterministically, by the deadline or with `ShutdownTimeoutException`.

### Product

One change in `Amp.Nfc/PlaySession.cs`, inside the `finally` block of `RunCoreAsync`:

```csharp
controller.Stop();
// Close mpv before waiting: a command already sent fails now instead of holding the stop until
// its reply deadline. Superseded first, so that failure is not reported as an album outcome.
mpv.Dispose();
try { await controller.WhenIdleAsync().WaitAsync(options.ShutdownTimeout); } ...
```

## Ordering and safety

1. **Stop before dispose.** `controller.Stop()` advances the generation first. The in-flight commit then fails with `ConnectionClosed`, and so does the `stop` that `FailIncompleteAsync` sends on the closed stream (`ObjectDisposedException`/`IOException` → `Lose`, which is silent after dispose). The resulting `AlbumIncomplete` falls into the controller's catch with a stale generation, so nothing is logged as an album failure and there is no retry. Disposing first would log a spurious "Could not start album … Retrying".
2. **No new locks.** `Dispose` does not take `_operations`. The command in flight keeps holding `_operations` until its reply fails, and then it releases it. Later commands, including stale commits and transport, fail fast on the closed connection.
3. **Waiting for idle.** The wait stays the same, with the same deadline and the same abandonment message. A preparation that ignores cancellation (the `Pending_work…` test) still overruns exactly as before. Mpv resources are now released before either deadline starts to matter, which also closes the F1 window in practice.
4. **Package A.** Both packages keep `Dispose` idempotent. After A, the outer `hooks.RunAll` and the `using` dispose that come later wait for, or return after, the teardown that is already complete. There is no deadlock: nobody holds A's teardown lock across an `await`, and nobody calls `Dispose` while holding `_gate`. A still matters on its own, for example for an overrun while the explicit dispose is in progress. The two packages touch disjoint files. Integrate B after A and verify the combined revision.
5. **Normal replacement and playback are unchanged.** The edit runs only after the scan loop has exited, whether by a stop or a `FatalRunException`. On the fatal path mpv was already being disposed at scope exit; it is now disposed a few lines earlier.
6. **Input controls.** Input controls stay open during the idle wait. On a graceful stop their apply loop is already cancelled. On a fatal path a control in that window gets an `MpvException`, which `InputControls` logs as "Control … failed". Disposal of `input` and of the reader lock is unchanged.
7. **README.** The README sequence ("cancels pending album work, closes … mpv IPC, stops the mpv process, removes its own mpv socket … exits 0") now holds when a command is in flight. No documentation change is needed.

## Assumptions and open evidence

- **Two other PlaySessionTests failed under contention in scratch.**
  - Setup: 5 runs of the PlaySessionTests class pinned to 2 cores with 2 busy loops.
  - `Stop_while…` and `Pending_work…` did not fail.
  - `A_missing_input_device_is_a_logged_degradation_and_albums_still_play` failed at line 529, 3 times.
  - `Controls_run_inside_the_play_session_and_reach_the_player_through_the_device` failed at line 498, 2 times.
  - Both assertions come before `stop.Cancel()`, so by code reading the `finally` change cannot reach them.
  - Neither appeared in the 6 earlier full-suite contention runs on the base. Those runs were a different mode (full suite, not a class filter), so it is unresolved whether they are base load flakes or something else.
  - The Implementer must settle this with a like-for-like comparison of base and fix (below) and escalate if the fix is worse.
- **I did not run other harnesses.** The contention runs are not representative of GitHub runners beyond what the CI logs already show.

## Package B (ready under D2(a); integrates after Package A)

- **Base:** `master` at `91c264d`, or the Package A revision if it has already been accepted. Use a new branch.
- **Owned files:**
  - `Amp.Nfc/PlaySession.cs`: the `RunCoreAsync` `finally` block only.
  - `Amp.Nfc.Tests/PlaySessionTests.cs`: `Stop_while_mpv_never_answers…` synchronization only.
- **Protected:** every assertion and timeout, `Mpv*.cs` (owned by Package A), the other tests, workflows, `deploy/`, README and the coordination reports.

Verification (worktree root; bound each `dotnet test` at 300 s; record each load process PID (`$!`) and kill exactly those PIDs; never use global `ps`/`pgrep`/`pkill` patterns, because other workers may run identical load):

```sh
# 1 regression first, product unchanged: expect 3/3 failures of the target test
for i in 1 2 3; do dotnet test --filter "FullyQualifiedName~Stop_while_mpv_never_answers"; done
# 2 after the fix: 3/3 pass; full suite 3/3 unloaded; deploy scripts
dotnet build && dotnet test
deploy/test-lucifer-maint.sh && deploy/test-lucifer-install.sh && deploy/test-lucifer-bootstrap.sh
# 3 like-for-like contention (2 busy loops pinned with the tests to cores 0,1), base and fix,
#    10 runs each of the PlaySessionTests class and 10 runs of the full suite; tabulate failures per test
```

**Observable acceptance:**

- With the product unchanged, the target test fails every time; after the fix it passes, with a graceful return, `elapsed < ShutdownTimeout`, the child dead and the socket gone.
- No assertion or timeout is changed.
- Under contention the fix adds no failures compared with the base. With Package A integrated, `Stop_while…` and `Pending_work…` have 0 failures.
- Any other failures are reported as base flakes with evidence, never retried away.

**Review:** an independent Reviewer checks the combined A+B revision for:

- stop-then-dispose ordering and generation silence;
- no lock inversion with A;
- unchanged replacement, transport and fatal paths;
- the test really holds an unanswered `loadfile` at stop;
- the before and after contention tables.

The two-failed-cycle limit applies.

**Escalate** if the fix needs `Mpv*.cs`, `SelectionController.cs`, a timeout or assertion change, or if contention shows the fix is worse than the base.

## Copyable Implementer assignment

```markdown
# Assignment WORK-11 release-stop-v1 (role: implementer)
Task/work: install-update / WORK-11. Workspace: new worktree, new branch ruach/lucifer-release-stop (check unused), base master@91c264d80208242f304e3b1ab496921a8efb81cc (or the accepted WORK-10 revision if the Coordinator names one).
Outcome: a stop while an mpv command is unanswered returns gracefully within the shutdown deadline with mpv and its socket released; the test deterministically exercises that case.
Context: docs/coordination/install-update/release-stop-plan.md (design, ordering, acceptance); release-recovery-plan.md F3; README.md graceful-stop paragraph. Disposition D2(a): preserve the existing contract and assertions.
Scope: Amp.Nfc/PlaySession.cs (RunCoreAsync finally: controller.Stop() then mpv.Dispose() before the idle wait, with the comment); Amp.Nfc.Tests/PlaySessionTests.cs (Stop_while_mpv_never_answers… synchronization only: handlerSet/received with RunContinuationsAsynchronously, stop only after the peer received loadfile). Protected: all assertions and timeouts, Mpv*.cs (WORK-10), other tests, workflows, deploy/, README, coordination reports.
Dependencies: integrates after WORK-10 (Package A); files are disjoint, combined verification and review happen on the merged revision.
Acceptance and verification: the plan's Package B section, exactly (regression first 3/3 failing; fix 3/3 passing; full suite 3/3; deploy scripts; base-vs-fix contention tables with load reaped and checked). Report other contention failures as evidence; do not retry until green.
Restrictions: no push, tag, release, workflow dispatch, settings change, global or host/Pi install; neutral commit identity, no AI trailers; disposable logs outside the repository.
Scope changes: stop and justify in the report (see the plan's escalation list); the Coordinator decides.
Handoff: write docs/coordination/install-update/reports/release-stop.md with the ruach-handoff leading block (candidate/tested revisions), validate with --repo, commit this assignment unchanged with the report.
```
