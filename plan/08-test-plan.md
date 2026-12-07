# Test cases and unattended runner contract

Testing is mandatory in the specification. **Beyond the slides — G06:** the supplied L9 PDF does not contain the promised automated-testing section; E7 is a useful reasoning exercise, not a test framework tutorial. Explain the extra testing concepts before writing them. Start each feature's tests when that feature is implemented; T40 completes the suite and T41 packages it.

The cases below are planned, not executed. All begin **NOT RUN**. Add actual filenames, test names and results to your student-written test document/scoreboard.

## Unit tests with no live API

| ID | Task | Given/action | Expected invariant |
| --- | --- | --- | --- |
| U01 | T18,T25 | Valid encoded API question with special characters | Decode question/all four options exactly once; correct identity retained |
| U02 | T18,T25 | Malformed JSON, missing keys or wrong types | Typed failure or explicit documented fallback, never a corrupted playable question |
| U03 | T18,T25 | Empty question list/categories and API-level failure in HTTP 200 | Distinguish empty data from API error |
| U04 | T18,T25 | Shuffled option order, long/unicode/encoded answer text | Four unique option IDs and correct answer mapping preserved |
| U05 | T31 | Correct answer at start/middle/deadline | Exact D01 score/time bonus, nonnegative clamped time |
| U06 | T31 | Consecutive correct, wrong, timeout and skip | Exact D01 streak transitions and points |
| U07 | T32 | 50/50 across all correct-option positions using controlled randomness | Exactly two distinct wrong options hidden; correct remains |
| U08 | T31,T32 | Setup/start/answer/finish and invalid repeat commands | setup → playing → finished; no answer/finalize twice |
| U09 | T31 | Fake clock advances; rotate/rebuild; background/resume | Deadline/session follows D02; no new timer or score reset |
| U10 | T34 | Higher/lower/equal challenge score/time | Deterministic D04 comparison and tie outcome |
| U11 | T24 | First question request without session token | Obtain/attach token in actual API-required transport |
| U12 | T24 | API reports invalid/expired/exhausted token | Bounded token recovery; original request retried as designed |
| U13 | T24 | Concurrent requests need token refresh | No recursive refresh storm/deadlock; correct client spacing |
| U14 | T24 | Timeouts/server failures/rate-limit response | Correct backoff/spacing using fake time and finite retry limit |
| U15 | T24 | Non-retryable error/retry exhaustion | Typed friendly exception; no endless retry |
| U16 | T24 | Dev versus prod configuration | Correct central values; logging enabled only for dev |
| U17 | T20,T25 | Cached category pool partly used; restart; pool exhausted | No repeat until defined category pool exhausted; usage durable |
| U18 | T26 | Completion repository call with failing local write | Match/answers/queue transaction all succeeds or all fails |
| U19 | T26 | Remote accepted score, acknowledgement lost, replay | Same operation ID; no duplicate contribution |
| U20 | T26 | Pending item failure/restart/other account signs in | Durable retry state; wrong account cannot upload the item |
| U21 | T35 | Lower/higher weekly result and boundary/delayed upload | Best eligible score preserved by D03 |
| U22 | T22 | Nickname length 2/3/15/16, whitespace/case variants | Range and normalization policy applied |
| U23 | T09,T33 | 1/2/4/5 players; repeated normalized names | Only 2–4 unique names accepted for pass-and-play |
| U24 | T09 | Question counts 4/5/50/51 and nonnumeric input | Only valid 5–50 accepted |
| U25 | T13,T36 | Blank question; empty/duplicate options; 0/1/2 correct | Only four distinct nonempty options and exactly one correct accepted |
| U26 | T23 | Repository waiting/success/empty/failure responses | ViewModel states/notifications match; no network logic in View |
| U27 | T36 | Pack revision changed while queued offline edit waits | Chosen conflict/version policy followed |
| U28 | T38 | “A”, “option B”, exact text, ambiguous/no match | Map only one available option; late/ambiguous answer rejected |
| U29 | T35,T37 | History with skipped/timed-out answers and day boundaries | Correct accuracy denominator, daily completion and streak policy |
| U30 | T18,T20 | Model → SQLite Map → model round-trip | Values, IDs and snapshots preserved |
| U31 | T06,T37 | Saved preferences restored or missing | Correct theme/voice/reminder defaults and persisted choices |
| U32 | T33 | Per-player turns/scores/lifelines | One player's action cannot change another player's totals |

Use mocked repositories/data sources for ViewModel tests; fake the Dio boundary for interceptor tests and a fake clock/random source for game tests. Do not rely on live HTTP, live wall-clock sleeps or unpredictable answer ordering. Database integration can use an isolated test database with the same schema; fake repository tests alone do not prove SQL constraints.

## Widget tests

| ID | Task | Action | Expected |
| --- | --- | --- | --- |
| W01 | T07,T09 | Submit invalid auth/setup forms | Specific validation errors; no start/login call on invalid form |
| W02 | T10 | Render narrow portrait and wide/landscape constraints | Four options in one column versus 2×2; readable theme styles |
| W03 | T09,T10 | Change constraints/orientation during entered draft/session | Same values, selected option and timer/session identity |
| W04 | T06,T14 | Switch both themes across all screen groups | Theme-derived styling, saved mode and no overflow |
| W05 | T31,T32 | Answer twice rapidly or after timeout/finish | One accepted action, correct disabled state |
| W06 | T32 | Use 50/50 then answer | Exactly two wrong options disabled/hidden; score correct |
| W07 | T13,T36 | Add/edit pack question and submit invalid choices | Draft preserved and errors displayed |
| W08 | T12,T23 | Loading/empty/error/data for rankings/history/packs | Each state meaningful and retry action wired |
| W09 | T38 | Fake speech availability/result/failure | Helpful UI, unique answer command, no duplicate action |
| W10 | T14,T39 | Route action/notification intent through auth | Correct destination after allowed sign-in, predictable Back |
| W11 | T33 | Pass-and-play handoff | Next identity visible; previous answer not exposed contrary to D06 |
| W12 | T11,T37 | Open saved review/history | Original choices/correct answers/time displayed accurately |

## Device integration, persistence and conflict tests

| ID | Task | Workflow | Evidence/expected |
| --- | --- | --- | --- |
| I01 | T31,T40 | Start solo → answer all → Results → History | Saved match/answers and one durable pending score (explicit specification example) |
| I02 | T20,T25 | Fetch/cache → disconnect → play → restart | Previously loaded questions available; used pool persists |
| I03 | T26 | Finish offline → force-close → reconnect/reopen | Queue survives and upload counted once |
| I04 | T26 | Drop acknowledgement after cloud acceptance, then replay | One contribution despite multiple attempts |
| I05 | T22 | Register/login/recovery/sign-out/guest/upgrade | Identity/routes/data policy correct |
| I06 | T34 | Two accounts/devices send and complete same challenge | Identical question snapshots; sent/received/result views correct |
| I07 | T34 | Same challenge completion attempted concurrently/repeatedly | Only first accepted completion according to D04; later attempt rejected |
| I08 | T35 | Concurrent lower/higher weekly uploads | Best score retained; no lost update |
| I09 | T22 | Two clients claim normalized identical nickname | One succeeds; other receives meaningful failure |
| I10 | T27 | Account A attempts unauthorized B document/pack/attempt update | Firestore rules reject, not only UI prevents |
| I11 | T19 | Fresh install, reopen, supported upgrade fixture | Expected schema/data preserved; failure does not partially upgrade |
| I12 | T20 | Inactive → inspect protected DB → resume | Encryption requirement proven; data readable only through intended authorized path |
| I13 | T31 | Rotate during live countdown and after answer | No reset/double timer/duplicate score |
| I14 | T33 | 2-player and 4-player full match | Independent scores, correct final ranking, saved participants |
| I15 | T36 | Create/edit/share → second account load → offline play | Permissions/version/snapshots preserved |
| I16 | T38 | TTS then answer with voice; deny/unavailable speech | Correct mapping and cleanup; manual play still works |
| I17 | T39 | Friend challenge/result notifications in each required app state | Event delivered; tap opens right related screen |
| I18 | T39 | Daily/streak schedule, reschedule, opt-out, time boundary | Correct delivery/cancellation without duplicates |
| I19 | T39 | Tap notification while signed out/terminated | Launch/auth/access guard then correct destination |
| I20 | T06,T37 | Settings/profile/history after restart | Persisted choice and aggregates correct |
| I21 | T26 | User A pending items; sign out; sign in B | No cross-account upload/data leak |
| I22 | T41,T44 | Unzip clean checkout/test package, run README entry | No undocumented setup, all suites run and logs created |

Split cases where needed into explicit reproducible automated steps. Record device IDs, test data, permission setup, API mocks, Firebase test environment and build/configuration. Not all physical speech/notification/encryption properties are proved by a mocked widget; keep real emulator evidence alongside deterministic tests. If a case needs human interaction, it is not yet part of the unattended package until provisioning/automation is implemented.

## Required script behavior

Choose one shell entry point supported by the course: bash from Linux shell OR PowerShell launched from the Windows command prompt. The script itself is written at T41 after explaining G06 and establishing the actual test setup.

1. Validate tools, working directory, environment/config values and connected device targets. Fail with a useful log if missing; never guess a device when two are connected.
2. Prepare isolated test data/accounts/mocks and permission state without prompts. Document any required one-time environment provisioning clearly.
3. Run static checks and unit/widget suites; no live API needed.
4. Build the intended testable Android artifact and use adb to install it on the correct emulator(s). Integrate with Flutter's integration runner as required by the chosen setup; installing an APK alone does not execute Flutter tests.
5. Run all packaged integration cases, including two-device orchestration if used. Record test events and device logs, preserving exit codes.
6. Write timestamped logs, test suite summary, source/build/device/environment IDs and a real pass/fail scoreboard. A failing command cannot become a success merely because logging used a pipe.
7. Clean up test state as documented and exit nonzero if any required test failed. Prove this by running an intentionally failing test once during runner development, then remove the intentional failure.

## Scoreboard template

Maintain a table in your own project document, with one actual result per case/run. Initial state is NOT RUN for every case.

| Case ID | File/test name | Build/commit | Device/environment | Expected | Actual | Status | Log/screenshot | Bug ID |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| I01 | To implement | — | — | History + queued score | — | NOT RUN | — | — |

Use PASS / FAIL / BLOCKED / NOT RUN. Separate a manually verified scenario from its automated version. Do not use a test-count percentage to hide uncovered required layers or conflicts.
