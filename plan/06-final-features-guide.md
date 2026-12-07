# Final guided feature and delivery tasks

Complete the game modes and quality requirements. Start corresponding tests alongside features; the later test tasks are completion/package gates.

Read abbreviations resolve to exact files in [README](README.md#reading-key). Page numbers are physical PDF pages. File paths are relative to quiz_arena/ unless prefixed plan/. Gap and decision IDs resolve in [the gaps file](11-course-gaps-and-decisions.md).

## T31 — Implement the solo session, timer and scoring

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** L9 pp.7–22,27–38; E7 pp.5,12–13; L2 pp.12,15–17. Exact game policy is project design D01/D02.

**Files/places:** logic/game_session.dart; scoring.dart; services/game_clock.dart; game_view_model.dart; match_repository.dart.

**Write/do:**

1. Agree scoring formula, timer duration, rounding and background policy before implementation. Model setup → playing → finished and legal commands.
2. Load an immutable ordered question/option set into a single session owner; record answers as they occur and prohibit double-submit.
3. Represent remaining time from the agreed clock/deadline model rather than resetting a timer in build or on rotation. Ensure background/resume follows the chosen policy.
4. On final answer/timeout sequence, finalize once, persist match and answers and queue score through the repository.

**Check:** One full solo game produces one history row and one pending operation. Rotating does not reset countdown/score or duplicate timers; rapid taps cannot score twice.

**Save:** Save deterministic score/clock tests and a short rotation clip for evidence. Add real history/queue screenshots after completion.

## T32 — Implement lifelines and accurate review

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** L2 pp.15–17,22; L9 pp.17,30; E7 pp.20,23 for state updates. Lifeline algorithm is specification-derived.

**Files/places:** logic/lifelines.dart; game_view_model.dart; results_view_model.dart; answer review widgets.

**Write/do:**

1. 50/50: select two distinct wrong option IDs; leave the correct option and one wrong option available. Preserve original IDs/letters after hiding options.
2. Implement skip and its scoring/streak/time behavior from D01. Define whether each lifeline is once per game or per player in D02/D06.
3. Persist chosen/correct answers, actual elapsed time and timeout/skip outcomes so review remains accurate offline.
4. Disable answer/lifeline actions after finalization and during invalid session transitions.

**Check:** Test different answer orders: correct never removed, exactly two wrong removed. Review matches stored answers and time, including skip/timeout.

**Save:** Capture lifeline and review states. Add mandatory lifeline/state unit-test results to scoreboard.

## T33 — Implement 2–4 player pass-and-play

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** L9 pp.14–21,27–38; E3 pp.11–18. D06 defines turn/privacy/fairness rules.

**Files/places:** game_session.dart; setup/game ViewModels; turn handoff layout and results summary.

**Write/do:**

1. Validate unique normalized player names and player count. Establish whether all players use identical questions and what turn order/privacy screen prevents answer exposure.
2. Track separate score, streak and lifeline state per player. Show a clear handoff before the next player sees a question.
3. Save all participant identities and per-player answers in the match design; do not overwrite one player results with another.

**Check:** Run with 2 and 4 players, repeated names and rotation during handoff. Rankings/ties follow the chosen rule and stored history identifies each participant.

**Save:** Save setup/handoff/final comparison screenshots and tests. Record privacy/fairness behavior in your own user-guide notes.

## T34 — Implement remote friend challenges with exact snapshots

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** L6 pp.29–32,40–42; E5 pp.51–58; L9 pp.27–38. G03 atomicity and D04 result comparison are prerequisites.

**Files/places:** challenge repository/cloud source; challenges/game ViewModels; challenge views.

**Write/do:**

1. On account A, send a challenge to B containing an immutable exact question set, option order/IDs, rule version and required game configuration.
2. On account B, open that challenge and play from its stored set, not a newly fetched API list. Compare results using the agreed score/time/tie policy.
3. Persist attempts locally but atomically accept only the first completed remote attempt per player/challenge. Decide offline/concurrent acceptance semantics explicitly.
4. Use two emulators or emulator + phone. A second completion/reinstall/retry must not overwrite the first accepted completion.

**Check:** Both accounts receive the same questions; sent/received lists update; duplicate completion is rejected and comparison is deterministic.

**Save:** Capture both devices showing matching question identity and result. Save rejection/race tests and challenge document evidence.

## T35 — Implement rankings, daily challenge and streaks

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** L6 pp.29–32; E5 pp.51–56; L9 pp.27–38. D01/D03/D07 and G03 set policy/atomic strategy.

**Files/places:** leaderboard/home repositories and ViewModels; reporting_metrics.dart; rankings/Home views.

**Write/do:**

1. Implement global ranking semantics and one best weekly entry per player/week. A lower late upload must not replace a higher score; retries must not increment totals twice.
2. Define week/day timezone and daily challenge identity; ensure daily participants receive the same stored challenge set for that day.
3. Compute current streak from qualifying completed days and the agreed skip/miss rule. Avoid deriving a streak from how often Home is opened.
4. Verify offline delayed uploads with a recorded played-at/week policy; define trusted-time limitations under client-only constraints.

**Check:** Boundary/tie/lower-score/retry tests pass; Home daily state and streak match history; global and weekly lists follow documented rules.

**Save:** Capture global/weekly rankings and daily/streak states; save week-boundary/conflict tests and query/index evidence.

## T36 — Complete pack authoring, editing, sharing and offline play

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** E3 pp.7–18; E4 pp.20–32; L6 pp.29–32,40–42.

**Files/places:** pack repository/local/cloud sources; pack editor ViewModel; pack views.

**Write/do:**

1. Persist validated pack drafts and questions locally with ownership/order/version. Saving offline enqueues a durable cloud change.
2. Share immutable playable pack versions or use the settled edit/version policy; existing completed matches/challenges retain their original question snapshot.
3. Allow only owners to edit; other users browse/download shared packs and play downloaded packs offline.
4. Run the same game engine for API/cached/custom questions. Keep four-option/exactly-one-correct validation on load/save as well as in widgets.

**Check:** Create → edit → share → load on account B → offline play works. Duplicate/blank answers and multiple/no correct selections are rejected.

**Save:** Capture pack lifecycle on both accounts and an offline run; save ownership/conflict/validation test evidence.

## T37 — Complete real profile, history, accuracy and settings

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** L4 pp.12–14; E4 pp.10–15; E5 pp.33–38; L9 pp.32–35. G08 for chart technique.

**Files/places:** profile/results/settings ViewModels; reporting_metrics.dart; profile/history/accuracy/settings views.

**Write/do:**

1. Load match/answer records into history and detail/review. Compute accuracy from the agreed eligible answer denominator; define skip/timeout treatment.
2. Render an actual labeled accuracy chart using the explained G08 extension, with empty/small-data states and readable light/dark colors.
3. Make nickname/profile updates respect uniqueness; persist theme/voice/reminder preferences. Scope guest/account data consistently.

**Check:** Shown totals match database records; selecting a history entry gives its original question/answer snapshot; settings persist after restart.

**Save:** Capture populated history/chart/profile/settings and empty states. Record formula/data source for the chart and actual checks.

## T38 — Add TTS and speech controls across main screens

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** L8 pp.29–38; L2 pp.15–16. Explain any platform permission/setup details beyond the supplied slides before using them.

**Files/places:** services/speech_service.dart; relevant ViewModels and main-screen controls.

**Write/do:**

1. Configure TTS to read question plus A/B/C/D text. Avoid speaking hidden 50/50 answers as though still selectable.
2. Initialize recognition and map A, option B and normalized answer text to a unique available option ID; reject ambiguous/no-match/late input.
3. Add the agreed main-screen command vocabulary for Home/setup/game/results/rankings/profile/packs; show available commands in an accessible help control.
4. Stop TTS before listening and stop listening/speech on leave/background as appropriate. Handle unavailable recognition and permission denial without losing game state.

**Check:** Voice can navigate main flows and answer correctly, with no duplicate submission or app hearing its own speech. Manual controls remain usable.

**Save:** Record a short voice test clip and command matrix; save tests with fake speech results. Later use a brief working example in the final video.

## T39 — Implement the four notification events and tap routes

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** L6 pp.37–39; L3 pp.52–58. G05 must resolve scheduling, trusted remote sending and background tap handling.

**Files/places:** notification_service.dart; app_routes.dart; Home/challenge/settings state.

**Write/do:**

1. Implement incoming challenge, result-ready, daily reminder and streak-expiry warning using the verified no-paid-service/no-Cloud-Functions architecture, explained under G05.
2. Schedule/cancel reminders as state/preferences change; avoid duplicate reminders after every restart. Do not embed privileged FCM sender credentials in the APK.
3. For each event define route target and payload identity; when signed out preserve intent until sign-in, then verify access.
4. Test foreground, background and terminated launch plus permission-denied behavior. A foreground Firestore listener alone is not proof of remote delivery while the app is terminated.

**Check:** All four events work in the agreed required states and tapping opens the correct challenge/daily screen; no privileged credentials are shipped.

**Save:** Save notification/app-state matrix, screenshots and actual delivery/tap logs. Record any unresolved limitation honestly; it blocks full completion.

## T40 — Complete the automated test suites

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** 08-test-plan.md; E7 pp.4–23 as conceptual review only. G06 identifies the extra testing instruction needed; explain it before use.

**Files/places:** test/; integration_test/; test-results/; docs/test-cases.md.

**Write/do:**

1. Write mandatory model/core/repository/ViewModel/interceptor tests alongside each implementation; use fixtures and fake time/random/network for deterministic checks.
2. Add widget tests for the form/layout/state flows and integration tests for full solo/history/pending queue and account/challenge flows.
3. API tests must run offline. Isolate Firebase/notification transport from deterministic tests; separately document any documented emulator/service integration environment.
4. Map every test ID to an actual file/test name. Run failures, fix causes and record results; never create a scoreboard by assumption.

**Check:** All specified logic and layers have executable coverage; no unit test silently depends on a live API or arbitrary sleep.

**Save:** Save runner output per build and update actual status in scoreboard. Mark unimplemented/blocked cases explicitly.

## T41 — Create and prove the unattended adb test package

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** Project auto-test instructions; G06 for scripts/adb/device runner integration.

**Files/places:** scripts/run_all_tests.sh OR .ps1; test package README; test-results/.

**Write/do:**

1. Choose Linux bash or Windows PowerShell once, then document exact supported tools, working directory, device IDs and build configuration.
2. Implement preflight, build/install via adb, unit/widget run, device integration run, log capture, cleanup and nonzero failure status. Preserve failing exit codes when piping to log files.
3. Provision permission/test accounts/data through the documented test environment so the script needs no taps or hidden manual setup. For two-device cases document/provision both device targets.
4. Run the package from a fresh checkout/environment following only the README. Ensure the APK used by device tests matches the tested source/configuration.

**Check:** One command runs every packaged test suite unattended, creates logs and a summary, and fails visibly for an intentionally failing case.

**Save:** Save the actual unattended run log, script version and tested commit. This package is a required separate final upload.

## T42 — Perform final regression and capture final evidence

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** All feature reading; 08-test-plan.md; 09-evidence-and-reporting.md.

**Files/places:** test-results/; evidence/final/; docs/known-bugs.md; reports draft.

**Write/do:**

1. Run every requirement scenario on the submission build, including offline/restart/reconnect, two-device challenge, rotation and inactive encryption.
2. Check all layouts/themes, voice/notification failure cases and unique-name/concurrent conflict handling. Re-run the unattended package.
3. Capture final screenshots only after fixes. Record known bugs with reproduction, severity and impact; do not claim incomplete requirements pass.

**Check:** Build, screenshots, logs, rules/schema and test scoreboard all refer to the same recorded version.

**Save:** Keep final screenshot matrix, actual scoreboard/logs, Git activity and known-bug list. Freeze the feature set before video recording.

## T43 — Finish your project document and record the two-minute demo

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** Project R6 and final delivery instructions; 09-evidence-and-reporting.md.

**Files/places:** docs/reports/final.docx and final.pdf; evidence/video/; unlisted YouTube upload.

**Write/do:**

1. Write each report section yourself, including your own app survey and 15+ verified citations from your research log. Insert actual screenshots/code/navigation/test/contribution evidence.
2. After T42 passes, rehearse the timed storyboard and record the final two-minute video from the tested build. Include compact proof of both layouts/themes, gameplay, offline queue and friend/cloud features.
3. Upload unlisted, open the link in a signed-out/private browser session and add it to the report. Export PDF, reopen it and verify all sections/links/screenshots.

**Check:** Video is about two minutes, viewable by link, and demonstrates the version described in the PDF. Report wording/results reflect your own work.

**Save:** Save source Word/PDF, original video, final URL and a working-link check. Do not record the final demo while major flows are still broken.

## T44 — Package, tag, submit individually and rehearse the group demonstration

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** Project final submission and rubric; 10-run-and-submit.md.

**Files/places:** Final APK/ZIP/test package/PDF; private Git tags and contribution evidence.

**Write/do:**

1. Tag the actual tested source as the agreed Final Delivery tag, push code/tags and verify instructor access. Rebuild/package consistently and confirm the tag/source/build relationship.
2. Prepare a clean project ZIP with required source/config/instructions but no credentials/build caches; prepare the separate complete test package. Rename each student APK as instructed.
3. Each student uploads report PDF, project ZIP, own renamed APK and test package; verify receipts and report video link before deadline.
4. Rehearse together on two devices: each member shows their contribution and explains architecture, code, conflict rules and tests. All attend the scheduled demo.

**Check:** Fresh extraction can run/build/tests using instructions; APK installs; every individual submission is confirmed and team demo responsibilities are known.

**Save:** Save delivery inventory, filenames, hashes/build IDs if used, upload receipts, final tag and per-person rehearsal checklist. Mark project complete only after required delivery/demonstration steps actually occur.
