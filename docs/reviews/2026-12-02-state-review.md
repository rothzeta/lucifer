# Lucifer state review and next steps

**Reviewed:** 2 December 2026  
**Repository:** [rothzeta/lucifer](https://github.com/rothzeta/lucifer)  
**Baseline:** [3dc0a34139a11a8092be120b0f774777ca8f1cdb](https://github.com/rothzeta/lucifer/commit/3dc0a34139a11a8092be120b0f774777ca8f1cdb) (code); `master` at `0ac5e1a` adds four docs-only commits

## Assessment

The v1 software is finished and published. V1 itself is not, because nothing has run on the Pi.

`master` holds all application code. The build has 0 errors and the 409 automated tests pass locally with .NET SDK 10.0.110 and an offline restore. The last CI run on master ([39622509097](https://github.com/rothzeta/lucifer/actions/runs/39622509097), 21 October 2026) is green: build, 409 tests, four shell suites and both runtime packages. The `deploy/test-*.sh` suites and `deploy/publish.sh` were not run in this review; CI ran them on `3dc0a34`.

No GitHub Release exists. The release workflow failed on both tags, `v0.1.0` and `v0.1.1`, on timing-sensitive tests that were fixed later on master. The documented `install.sh` path therefore cannot work yet.

The code is in good shape: small files, clear ownership, credentials kept out of logs and argv, bounded deadlines, and tests that go through real boundaries. The findings concern mostly what fakes cannot show.

## Task state

| Task | State | Evidence |
| --- | --- | --- |
| LUC-01 command surface | Done (software) | `Cli.cs`, `CommandLine.cs`; `CommandLineTests`, `BuiltProcessTests` |
| LUC-02 tag codec, verified write | Done (software) | `TagCodec.cs`, `TagWriter.cs`; no real tag written |
| LUC-03 external catalogue | Done (software) | `Catalogue.cs`, re-read per selection in `PlayerAlbumApplier.cs` |
| LUC-04 presence vs. selection | Done (software) | `SelectionController.cs`; simulated reader only |
| LUC-05 mpv IPC replies and status | Done (software) | `Mpv.Ipc.cs`, `Mpv.Status.cs`; fake mpv peer only |
| LUC-06 Navidrome outcomes | Done (software) | `Navidrome.cs`, `NavidromeOrdering.cs`; HTTP fixtures only |
| LUC-07 atomic album replacement | Done (software) | `Mpv.cs`; `AlbumPlaybackTests` |
| LUC-08 physical baseline | **Not started** | No Pi access; every device field in the acceptance record is pending |
| LUC-09 transport controls | Partial | Policy and evdev adapter exist; no key codes; controller never inspected |
| LUC-10 shutdown and recovery | Done (software) | `PlaySession.cs`, `Lifecycle.cs`, `ReaderWatch.cs`; see S01 |
| LUC-11 package and install | Partial | CI, `publish.sh`, unit, `install.sh`, `lucifer update` exist; no release published; never installed |
| LUC-12 release gate | Not started | Blocked on LUC-08 and LUC-11 |

Acceptance: 8 cases have an automated pass (A01, A04, A07, A09, A12, A13, A14, A17), 7 have only their automated half (A02, A05, A08, A10, A15, A16, A21), and 8 are device-only and not run (A03, A06, A11, A18, A19, A20, A22, A23). **No case is verified on hardware.** No PN532 read, tag write, mpv process, DAC output, live Navidrome call or systemd install has happened.

Scope grew beyond the plan after the 17 October candidate: a GitHub Releases installer, `lucifer update` and rollback, and CI fixture repairs. That work is reviewed and green but equally unproven on a Pi.

## Findings

### S01 The idle reader health probe never touches the reader

**High.** [Pn532SelectionReader lines 19–31](https://github.com/rothzeta/lucifer/blob/3dc0a34139a11a8092be120b0f774777ca8f1cdb/Amp.Nfc/Pn532SelectionReader.cs#L19-L31), [ReaderWatch lines 81–84](https://github.com/rothzeta/lucifer/blob/3dc0a34139a11a8092be120b0f774777ca8f1cdb/Amp.Nfc/ReaderWatch.cs#L81-L84).

`Check()` reads `reader.FirmwareVersion` and describes that as asking the PN532. In Iot.Device.Bindings 4.2.0 that property is a cached auto-property, set once at construction. `Check()` therefore always reports healthy, and the idle path in `ReaderWatch` can never fail. If an unplugged CH341 makes `ListPassiveTarget` return null instead of throwing, the service scans a dead reader forever and A19 fails silently. The tests pass because they inject a fake `IReaderHealth`.

Issue a real command, for example a SAM configuration or status request, and check its response. Confirm the unplug behaviour on the Pi. **Tasks: LUC-10, LUC-12.**

### S02 The documented install path cannot work

**High.** [INSTALL.md line 19](https://github.com/rothzeta/lucifer/blob/3dc0a34139a11a8092be120b0f774777ca8f1cdb/docs/install/INSTALL.md#L19), [install.sh line 79](https://github.com/rothzeta/lucifer/blob/3dc0a34139a11a8092be120b0f774777ca8f1cdb/install.sh#L79).

The README and INSTALL.md recommend `curl … install.sh | sudo bash`. The script fetches `releases/latest/download`, and no release exists. Both tags predate the CI fixes now on master. A new tag on green master is needed; `lucifer update` depends on it as well. **Task: LUC-11.**

### S03 mpv is fully silenced, so device bring-up will be blind

**Medium.** [Mpv.Launch lines 86–87](https://github.com/rothzeta/lucifer/blob/3dc0a34139a11a8092be120b0f774777ca8f1cdb/Amp.Nfc/Mpv.Launch.cs#L86-L87).

mpv runs with `--no-terminal --msg-level=all=no`, and its stdout and stderr are discarded. That keeps authenticated stream URLs out of the journal, but an ALSA or DAC failure will surface only as a generic `load failed` line. The default audio device `alsa/default:CARD=Pro` in `deploy/lucifer.env.example` is a guess.

Add an opt-in diagnostic level limited to the audio-output module, and confirm on the device that it prints no URL. Not changed in this review: it alters the credential-redaction policy, which needs the owner's decision. **Task: LUC-08 (diagnosis), then code.**

### S04 Gapless playback is likely to fail A22 as launched

**Medium.** [Mpv.Launch lines 77–92](https://github.com/rothzeta/lucifer/blob/3dc0a34139a11a8092be120b0f774777ca8f1cdb/Amp.Nfc/Mpv.Launch.cs#L77-L92).

`LaunchArguments` sets neither `--prefetch-playlist` nor `--gapless-audio`. With per-track HTTP streams on a Pi 3B, opening the next stream at track end usually adds an audible gap. This is a prediction, not a measurement. Listen on the device first, then change the flags. **Case: A22.**

### S05 A failed stream start is not retried while the tag stays put

**Medium.** [SelectionController lines 220–226](https://github.com/rothzeta/lucifer/blob/3dc0a34139a11a8092be120b0f774777ca8f1cdb/Amp.Nfc/SelectionController.cs#L220-L226), [PlaySession lines 84–86](https://github.com/rothzeta/lucifer/blob/3dc0a34139a11a8092be120b0f774777ca8f1cdb/Amp.Nfc/PlaySession.cs#L84-L86).

Once mpv accepts the queue, the controller is `Applied`. A later `Failed` status from `Mpv.Status.cs` is only logged. A Navidrome blip at the wrong moment leaves a silent device until the tag is lifted and replaced. This matches decision D07 but is a poor experience on a headless box. Decide whether to retry once on stream-start failure. **Decision: owner.**

### S06 The status documents were stale

**Low.** Corrected with this review. The README named an old delivery branch and 390 tests; the blackboard still said "Start LUC-01", "Two compiled mappings" and "runnable command pending"; the acceptance record cited `7dd4cf8`, which is not the published commit.

### S07 One reviewed fix is not merged

**Low.** `8e016b7` on `ruach/lucifer-publish` closes mpv before waiting for the controller on stop. Without it, [PlaySession lines 123–134](https://github.com/rothzeta/lucifer/blob/3dc0a34139a11a8092be120b0f774777ca8f1cdb/Amp.Nfc/PlaySession.cs#L123-L134) can wait out the 5 s reply deadline per outstanding command. It stays inside the 10 s shutdown limit, so this is latency, not a hang. **Decision: owner** (merge `8e016b7`, then delete the branch).

### S08 Process weight

**Low.** 144 coordination files and 238 commits surround about 3,900 lines of application code. Four days of CI-fixture review cycles produced an 8-line test change. Bound coordination effort before the next phase.

### Observation: one intermittent local test failure

In this review 1 of 18 local `dotnet test` runs had 1 failure in 409 (the first run, directly after a build). The stack showed `Process.Start` failing inside `Mpv.StartAsync` on a fake-mpv script written by the test. A concurrent write-then-exec of a shell script ("text file busy") is the likely cause; it was not confirmed. The other 17 runs passed 409/409. Watch CI for the same signature; if it recurs, retry the launch on that error in the test helper.

## Branch cleanup

`master` is canonical and holds all code. It was fast-forwarded to the former `ruach/lucifer-install-update` tip (`0ac5e1a`, docs-only over `3dc0a34`) and pushed. Nothing on any other branch is needed to build or ship.

| Group | Branches | Action |
| --- | --- | --- |
| Fully merged (14) | `ruach/lucifer-ci-*` (6), `ruach/lucifer-cli-impl`, `-cli-review`, `-gh-impl`, `-gh-review`, `-iu-impl`, `-iu-review`, `-iu-verify`, and now `ruach/lucifer-install-update` | Delete |
| Same code, parallel history (9) | `ruach/fix-3`, `fix-4`, `code-review-3`, `code-review-4`, `code-review-5`, `delivery-4`, `delivery-5`, `delivery-6`, `tmp-master-merge` | Delete. Non-docs trees of `delivery-5/6`, `fix-4` and `code-review-5` equal `452637b`, an ancestor of master |
| Unmerged docs only (3) | `ruach/lucifer-v1-orchestrator` (1 commit), `ruach/lucifer-cli-push` (2), `ruach/lucifer-release-plan` (3) | Delete unless the audit notes matter |
| Unmerged code (1) | `ruach/lucifer-publish` | Decide on `8e016b7` (S07), then delete; `76737b0` is superseded by `ec924cb` |
| **Pre-rewrite history (22)** | the former local `master` (now `archive/pre-rewrite-master`), `pr-1`, `ruach/luc-01…11-impl`, `ruach/v1-m1`, `ruach/v1-review-1`, `ruach/v1-review-2`, `ruach/readme-1`, `ruach/readme-review`, `ruach/delivery-2`, `ruach/delivery-3`, `ruach/code-review`, `ruach/code-review-2`, `ruach/fix-2` | **Delete locally and never push.** They descend from the old root `38c01fe`, whose commits carry personal data that the history rewrite removed. The remote history (root `f49202a`) is clean |

Several merged and parallel-history branches also exist on the remote and can be deleted there. `git fetch --prune` clears stale tracking refs (`origin/docs/lucifer-v1-completion`). Never merge a pre-rewrite branch into master; it has an unrelated root.

Before any push, check that every commit descends from `f49202a` (`git merge-base --is-ancestor f49202a <ref>`) and that no author address is a personal one.

## Next steps

| # | Step | Why | Size | Needs the owner with the Pi |
| --- | --- | --- | --- | --- |
| 1 | Tidy the repository: master canonical and pushed, checked out locally; delete the superseded branches above | One obvious branch; pre-rewrite refs are a leak risk | 30 min | No (master done; deletions pending owner approval) |
| 2 | **LUC-08 baseline on the Pi**: OS and userland architecture, mpv version, PN532 firmware, serial path, ring chip, ALSA name; run `tag read`, `tag write`, `play` from a built package; run `input inspect` on the controller | Milestone 0 of the plan, skipped so far. It decides between polish and hardware diagnosis, and settles `linux-arm64` vs. `linux-arm` | Half a day | **Yes** |
| 3 | Fix what step 2 and this review expose: a real reader health probe (S01), mpv flags for gapless and diagnostics (S03, S04), the input map; optionally `8e016b7` and a stream-start retry (S05, S07) | The known gaps between fakes and the device | 1–2 sessions | No, but informed by step 2 |
| 4 | Tag a release from green master (suggest `v1.0.0-rc1`) and confirm the release workflow attaches the six assets | Without a release, `install.sh` and `lucifer update` do not work | 1 hour | No (owner decides the version) |
| 5 | Install on the Pi from the release with `install.sh`; reboot; stop and restart; update and roll back once | Closes LUC-11 and the device halves of A02, A21, A23 | 2–3 hours | **Yes** |
| 6 | **LUC-12 acceptance run**: all 15 open device cases on the installed candidate, including a third album, a true multi-disc album, a continuous track pair, 20 placements, reader unplug and mpv kill. Then refresh README, blackboard and acceptance record | The definition of done for v1 | 1 day plus fixes | **Yes** |

If the Pi is not available soon, steps 1, 4 and the reader-probe part of step 3 are the only useful work. More software review cycles without device evidence will not move v1 forward.

## Not verifiable without the Pi

Radio coupling with the ceramic ring and its actual chip; PN532 behaviour on repeated polls of a stationary tag (A08, A09); what the binding does on USB unplug (A19); real mpv event ordering, audio output and gapless behaviour (A16, A22); the ALSA device name; controller key codes (A18); `KillMode=mixed` with a real mpv child (A20, A21); native dependencies of the self-contained package; systemd hardening against real devices; install, update and rollback on a real root (A23).
