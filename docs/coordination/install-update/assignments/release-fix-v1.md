# WORK-10 Package A: release gate fix, local implementation only

Role Implementer, follow canonical role and this bounded assignment; no Coordinator workflow. Reuse retained own worktree/branch ruach/lucifer-publish on preferred Sonnet medium auto-review. Fast-forward own branch to 41ab1c3732419a64e9bbd5888eabb6373756645c (plan/report evidence plus unchanged tagged product). Read release-recovery-plan.md and reports/release-plan.md. This is first fix/review cycle for the release blocker, after two failed workflow attempts were routed to Architect.

Owner authorizes a working install/update/release and existing assignment forbids weakening application/test/release expectations. Scope is a bounded repair of the confirmed release gate defect; no unrelated app refactor. No remote push/tag/release/dispatch/retry, settings/global config or real host/Pi installation. v0.1.0 stays at 91c264d; publication/version decision is unresolved. Prepare a concrete independently reviewed local fix first.

Package A scope only:
- Amp.Nfc/Mpv.cs Dispose path: synchronize teardown completion so each concurrent Dispose returns after owned child/socket are released. Preserve existing readers/lock invariants and bounded teardown; use Architect's smallest plan, report design blockers.
- Amp.Nfc.Tests/MpvTests.cs concurrent-dispose regression, test first, effects after each caller returns. Prefer deterministic synchronization; no unrelated test edits.
- Amp.Nfc.Tests/AlbumPlaybackTests.cs Transport_is_serialized_with_album_replacement only: use production-equivalent 5s reply deadline, retain all assertions and add Applied outcome assertion.
Protect all other product/test/deploy/workflow/docs files and Coordinator record/previous handoffs. In particular do not edit PlaySession.cs or Stop_while test yet: Architect is preparing Package B; wait for explicit amendment for it. Own unchanged assignment plus new reports/release-fix.md.

Verification from plan: show unfixed fault with regression/contention evidence (existing reproduced failure evidence may support baseline), then meaningful new regression and full build/test (3 unloaded passes); 10 bounded runs on two allowed CPU cores under controlled load, reap load with traps, report all failures (F3 is known and must not be retried away or its assertion weakened). All relevant deployment suites remain required once combined A+B complete; defer duplicate expensive verification until B integration if pending, explicitly mark partial A then. No test weakening, quarantine or retry-until-green. Keep logs in temp, tracked evidence neutral; no private home/host/user/email or forbidden coauthor trailers.

Integration ownership: same worker combines A and later explicitly assigned B, resolves only scoped conflicts, returns exact combined candidate/tested revision and source refs. Keep A commit separately identifiable. If B amendment hasn't arrived, complete A and report its status/known F3 honestly; no final acceptance inferred. Default two failed fix/review cycles then escalation.

Handoff canonical reports/release-fix.md with candidate/tested revisions, exact commands/results, changed scope, remaining F3, publication limits. Run validator --repo, commit assignment unchanged with report (creating commit separate). Independent combined verification/review follow; no remote delivery or cleanup.
