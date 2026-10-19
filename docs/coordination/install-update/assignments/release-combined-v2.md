# WORK-10/11 amendment v2: integrate Package B and verify A+B

Implementer role, release-fix-v1 safety/neutrality/test restrictions continue. Reuse same preferred worker/worktree branch ruach/lucifer-publish. Package A report 9b60fc48b52a3cf7c96043760051a3bc203ca6ba is partial and preserved unchanged, product76737b0. Integrate exact design evidence branch commit 681fd590510fc47a57dceb8455a169b370289b3d (normal local merge, no product changes there) while preserving Package A. Read release-stop-plan.md and reports/release-plan-v2.md. Architect session/worktree is closed; Coordinator read-only audit found no busy loops, so final controlled load can be exclusively yours.

Scope amendment Package B:
- Amp.Nfc/PlaySession.cs RunCoreAsync finally only: controller.Stop, then dispose mpv before waiting for idle, per design ordering/generation silence. Preserve deadlines and other lifecycle/lock ownership.
- Amp.Nfc.Tests/PlaySessionTests.cs Stop_while_mpv_never_answers... synchronization only: asynchronous handlerSet/received signals ensure loadfile is unanswered at peer before stop. Preserve every assertion and timeout.
- Package A source remains yours for integration/fixes strictly within previous Dispose/new-regression/one-serialization-test boundaries. No other files/product/workflows/deploy changes.
- New report reports/release-combined.md and this unchanged amendment; original plans/reports and Coordinator record protected.

Test-first B: new deterministic synchronization must fail on unchanged production code 3/3 and pass after B 3/3. Use scratch comparison without touching baseline branch or unrelated checkout. Do not reuse Architect scratch implementation as delivered code; implement/verify yourself. Keep A and B commits separately identifiable, return combined exact revision and integration sources/conflicts.

Final verification:
- Capture full stdout/stderr, exit statuses and preferably TRX per run in temp; never filter away failure details. Bound each run at300s, retain all failures, no retry-until-green.
- New A regression must be explained under controlled load, not dismissed as setup timing without failure evidence. Its startup fixture may use production-equivalent margins because it tests Dispose effects, not startup latency; post-Dispose assertions may not change. Existing transport assertion/timeouts beyond already authorized Reply5s/Applied remain protected; report if additional scope needed.
- Build plus full suite three unloaded passes; all deployment/maint/bootstrap suites after combined code.
- Follow both plans' like-for-like contention checks: base versus combined, class and full-suite comparisons, with ten combined full-suite runs and target/new-test zero failures. Retain per-test failure tables. Existing baseline reproduction evidence is context; do not count prior overlapping runs as acceptance. Any unrelated failures must be distinguished with captured baseline comparisons, not hidden. If the fix is worse or a protected timeout/assertion needs changing, stop and report.
- Record every load process PID immediately at creation, kill/wait only those owned PIDs via bounded cleanup traps. No global ps/grep/pgrep/pkill or jobs-pattern cleanup. Architect is no longer running load.
- Recheck both RID packages as needed for changed app binary (not unchanged-app evidence reuse); no real host/Pi install or architecture-specific binary execution.

No push/master changes/tag/release/dispatch/retry, no settings or global install. v0.1.0 stays unchanged; D1 publication owner decision remains pending. Prepare concrete reviewed local fixes only. Default two failed fix/review cycles before escalation.

Canonical handoff reports/release-combined.md with candidate/tested/source revisions, exact commands/results, full failure evidence disposition, scoped files, integration outcome and publication limits. Run validator --repo, commit both unchanged assignments as needed with report using neutral identity/no forbidden trailers; report creating SHA separately. Independent Reviewer follows on complete revision; no delivery or cleanup.
