task: WORK-16-cli-push-v2
status: blocked
outcome: "Master and annotated v0.1.1 pushed to origin as authorized (completed); release publication blocked: the tag-triggered release and tag CI failed on two existing application tests. No release or assets exist. Not retried, bypassed or fixed."
artifacts:
  - docs/coordination/install-update/reports/cli-publication-v2.md
  - docs/coordination/install-update/assignments/cli-push-v2.md
  - "origin refs/heads/master = af61d1a609533c7ed1bfdd3d66bedf7a3d9ed6a2"
  - "origin refs/tags/v0.1.1 tag object d7e45fa651a825ea9e6356c248b66930aa1b1047, peeled af61d1a609533c7ed1bfdd3d66bedf7a3d9ed6a2"
  - "https://github.com/rothzeta/lucifer/actions/runs/39350434577 (ci on master, success, attempt 1)"
  - "https://github.com/rothzeta/lucifer/actions/runs/39350436694 (ci on v0.1.1, failure, attempt 1)"
  - "https://github.com/rothzeta/lucifer/actions/runs/39350436703 (release on v0.1.1, failure at Test step, attempt 1)"
verification:
  - "Preconditions rechecked: origin URL git@github.com:rothzeta/lucifer.git; remote master 91c264d ancestor of af61d1a; product unchanged outside docs/coordination since tested 10de5dc; review report status complete; v0.1.1 absent locally/remotely, no releases; /opt/dev/lucifer still pr-1 at 3f09c09; owner worktree still on ruach/lucifer-install-update"
  - "Pushed af61d1a:refs/heads/master non-force, 91c264d..af61d1a; then annotated v0.1.1 on af61d1a, non-force push; git ls-remote confirms master, tag object and peeled tag"
  - "v0.1.0 unchanged: object 2bd917a, peeled 91c264d"
  - "Local master unchanged at 38c01feb7b528088dff57e3e95374c75e0bb3be8 (not renamed, reset or updated)"
  - "CI on master success. Tag ci and release both failed at Test: Amp.Nfc.Tests.dll Failed 2, Passed 406, Total 408"
  - "Failing: AlbumPlaybackTests.Invalid_or_unmapped_tag_leaves_playback_unchanged(release: none) Assert.Equal Collections differ; PlaySessionTests.Pending_work_that_ignores_cancellation_is_abandoned_at_the_deadline_with_a_failure Assert.False at PlaySessionTests.cs:line 263"
  - "gh release list empty: no Release v0.1.1, so asset, checksum and live bootstrap/update verification not run"
discoveries:
  - "Same suite passes in master ci but fails in tag ci and release for identical commit af61d1a; both failing tests look timing/ordering-sensitive (flaky) - unconfirmed, not investigated per restriction."
  - "Release v0.1.0 failed the same way earlier (runs 39337214259, 39337214285)."
blockers:
  - "Decision: tag release workflow blocked by existing application tests; a rerun, app fix or new tag version would need separate owner/Coordinator authorization."
candidate_revision: af61d1a609533c7ed1bfdd3d66bedf7a3d9ed6a2
tested_revision: 10de5dc2ef986b26320dc5d78afcf2bc85b80141
reviewed_revision: 9c4cbe3e0ab07ef4813f24dbbedbfbd89ac70156
delivered_revision: af61d1a609533c7ed1bfdd3d66bedf7a3d9ed6a2

## Validation

Canonical validator with --repo: ok=true, no diagnostics.
