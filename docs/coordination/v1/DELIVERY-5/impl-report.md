task: DELIVERY-5
role: implementer
status: complete
outcome: "Parts A and B done and verified; Part C prepared, NOT pushed (as assigned). Rewritten tips are in the scratch clone <scratch>/scrub (bare). The Coordinator pushes."
reviewed_revision: 4d48fce
candidate_revision: bcd61f265467146827b88ceea313eb1cae89a0fb
tested_revision: bcd61f265467146827b88ceea313eb1cae89a0fb
destination: "origin refs/heads/master, refs/heads/docs/lucifer-v1-completion, refs/heads/ruach/lucifer-v1-orchestrator (unchanged, not pushed)"
rewritten_tips:
  ruach/lucifer-v1-orchestrator: 13224918df7b17f651e4c0ab5c94d88e634cad3c
  master: 13a7a1e11b42914940758f1da9d38e0fd641cecd
  docs/lucifer-v1-completion: 93c59d2ede0e236046343defca44ab64596169df
tip_mapping:
  ruach/lucifer-v1-orchestrator: "fb0c9eb243f9ffc6841d1a34822942b975ceba2a (current origin) -> 13224918df7b17f651e4c0ab5c94d88e634cad3c (rewrite of unrewritten merge result bcd61f2)"
  master: "0d8d60d9730788a5d6573c0ecd1c107088ebaef7 -> 13a7a1e11b42914940758f1da9d38e0fd641cecd; master is an ancestor of the new orchestrator tip, so the new master is the old master rewritten, not yet fast-forwarded (see push_commands)"
  docs/lucifer-v1-completion: "93c59d2ede0e236046343defca44ab64596169df -> 93c59d2ede0e236046343defca44ab64596169df (maps to the same commit, as expected)"
artifacts:
  - docs/coordination/v1/DELIVERY-5/impl-report.md
  - "scratch clone <scratch>/scrub (bare, rewritten, origin remote added, ready to push); untouched pre-rewrite copy <scratch>/orig; commit map <scratch>/scrub/filter-repo/commit-map"
verification:
  - "Part A: merged ruach/fix-3, ruach/fix-4, ruach/code-review-3, ruach/code-review-4, ruach/code-review-5 with --no-ff. One conflict, add/add in docs/coordination/v1/CODE-REVIEW-3/review-assignment.md: the two sides differ only in that this branch holds the already scrubbed text (placeholders) and the review branch the raw paths. Resolved by keeping this branch's scrubbed version (the rewrite maps both to the same text). No other conflict."
  - "Part A: diff of the merge result against 4d48fce outside docs/ is empty; code tree == fix-4 code plus docs."
  - "Part A: dotnet build 0 warnings 0 errors; dotnet test Passed 408, Failed 0; deploy/test-lucifer-maint.sh: lucifer-maint ok."
  - "Part B (scan, after rewrite, 133 reachable commits of the three tips): 0 hits of the identifiers, the mail-provider word, the home root, the dev root and the ruach temp prefix in author/committer/message, 0 in any tree (git grep -I -i and git grep -a -i across git rev-list --all), 0 in path names. Author/committer identities: 132 commits as handle 'rothzeta', 1 as 'Rothzeta', all with the noreply email."
  - "Part B (diff): for all 133 commits mapped through the commit map: no unmapped commit, file lists identical, parent shape identical, 189 blob changes, all under docs/coordination/; 0 blob changes elsewhere (code, README, deploy, BLACKBOARD, blackboards, docs/reviews identical)."
  - "Part B (structure): master is an ancestor of the new orchestrator tip; docs/lucifer-v1-completion maps to the same commit."
  - "Part B (fresh clone of the rewritten orchestrator tip): build 0 warnings 0 errors; 408 tests pass; lucifer-maint ok; clean status."
  - "Not run: any push; post-push ls-remote."
tool: "git-filter-repo from a temporary venv, ONE invocation over the three tips in a scratch bare repo (fetched from this repository; its refs untouched), --replace-text, --replace-message (same file) and an email-only --mailmap."
substitutions: "email -> the noreply email; worktrees path -> <worktrees>; ruach path -> <ruach>; repo path -> <repo>; the dev root -> <dev>; home path -> <home>; the ruach temp prefix -> <tmp>/ruach-herdr; username (case-insensitive) -> <user>; leftover name words -> <name>; mail provider word -> <mail-domain>. Applied in that order, longest first."
beyond_authorized_list:
  - "Two substitutions beyond the DELIVERY-3 list, needed to reach the assigned zero-hit check: a bare home-root prefix (docs text naming the pattern, not a user) -> <home-root>/, and the ruach temp prefix without trailing hyphen -> '<tmp>/ruach-herdr'. Both occurred only under docs/coordination/ and in scrub-description text."
  - "Text in docs that describes the substitution list itself was rewritten by the same rules (for example an arrow between two placeholders). Documentation meaning is slightly degraded there; no code is affected."
  - "Generic lucifer-prefixed temp socket and directory names in code, tests and README stay unchanged (not personal, as reported in DELIVERY-3)."
push_commands: |
  # run from <scratch>/scrub (origin remote is configured). Old values re-checked with git ls-remote at report time.
  git ls-remote --heads origin   # expect master 0d8d60d9..., docs 93c59d2e..., orchestrator fb0c9eb2...
  git push --atomic \
    --force-with-lease=refs/heads/master:0d8d60d9730788a5d6573c0ecd1c107088ebaef7 \
    --force-with-lease=refs/heads/docs/lucifer-v1-completion:93c59d2ede0e236046343defca44ab64596169df \
    --force-with-lease=refs/heads/ruach/lucifer-v1-orchestrator:fb0c9eb243f9ffc6841d1a34822942b975ceba2a \
    origin \
    13a7a1e11b42914940758f1da9d38e0fd641cecd:refs/heads/master \
    93c59d2ede0e236046343defca44ab64596169df:refs/heads/docs/lucifer-v1-completion \
    13224918df7b17f651e4c0ab5c94d88e634cad3c:refs/heads/ruach/lucifer-v1-orchestrator
  # master as a fast-forward to the orchestrator tip (assignment: "master = rewritten master fast-forwarded to that same tip"):
  # use 13224918df7b17f651e4c0ab5c94d88e634cad3c:refs/heads/master in the first refspec instead of 13a7a1e1...; both are valid
  # because 13a7a1e1 is an ancestor of 13224918. Decide before pushing; the commands above push the plain rewritten master.
  # afterwards: git ls-remote --heads origin must show exactly the pushed tips.
remote_state:
  ls_remote_heads: "master 0d8d60d9..., docs/lucifer-v1-completion 93c59d2e..., ruach/lucifer-v1-orchestrator fb0c9eb2... (equal to the expected old values)."
  pull_refs: "refs/pull/1/head = 93c59d2ede0e236046343defca44ab64596169df, which equals the docs tip and is unchanged by the rewrite, so it does not keep old objects reachable. No refs/pull/1/merge is advertised now."
discoveries:
  - "Origin master (0d8d60d) is a merge commit that already contains the previously rewritten orchestrator history; its rewrite changes only because the new docs identifiers were re-scrubbed, so master and orchestrator both move."
  - "Only docs/coordination files needed changes; BLACKBOARD, blackboards and docs/reviews are already clean."
blockers: []
next_step: "Coordinator: choose master target (plain rewritten master 13a7a1e1 or fast-forwarded 13224918), then run the push commands from <scratch>/scrub."
