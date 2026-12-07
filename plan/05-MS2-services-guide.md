# MS2 guided service and database tasks

Connect the existing views to models, Provider, SQLite, Dio and Firebase. Gap-dependent work remains mandatory. Explain necessary extensions first, as the user has authorized; clarify genuine requirement ambiguities before choosing behavior.

Read abbreviations resolve to exact files in [README](README.md#reading-key). Page numbers are physical PDF pages. File paths are relative to quiz_arena/ unless prefixed plan/. Gap and decision IDs resolve in [the gaps file](11-course-gaps-and-decisions.md).

## T18 — Define typed models and repository contracts

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** L2 pp.17,21–22; L4 pp.40–43; L5 pp.16–18,31,37–40.

**Files/places:** models/; data/repositories/ contracts; logic/input_validators.dart; test/fixtures/.

**Write/do:**

1. List fields for player, category, decoded question, pack, match, answer, pending change and challenge. Give every option a stable ID distinct from its display position.
2. Define model → SQLite Map, SQLite Map → model and API → model conversions as applicable. Keep API encoding conversion in the model boundary; verify the exact encoding rules under G01.
3. Write repository method signatures for setup data, match finalization, history, queueing, pack operations and challenge completion. Contracts describe behavior; do not implement networking in ViewModels.
4. Create your own deterministic fixture data and start corresponding model tests once G06 is explained and the test setup is established.

**Check:** A screen can consume a typed fixture without knowing JSON/SQL. Correct-answer identity survives shuffling and rotation.

**Save:** Record a model/schema draft and fixture provenance. Commit the first models and tests you actually wrote.

## T19 — Write the initial database migration and upgrade path

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** L5 pp.15–22; S4 p.4; E4 pp.20–26. G07 covers multi-table migrations/transactions beyond the examples; explain the extension before implementation.

**Files/places:** data/local/app_database.dart; migrations/migration_v1.dart; docs/schema.md.

**Write/do:**

1. Follow 07-database-and-sync.md: define the eight required tables, keys, foreign keys, uniqueness and indexes before coding SQL.
2. Write your own version-1 CREATE operations inside the database creation flow. Configure relationship enforcement as the explained G07 setup specifies.
3. Separate versioned schema steps so existing data is not dropped on startup. For a future version, implement an incremental onUpgrade path only when a real schema change exists.
4. Validate a fresh database and a controlled upgrade preserving rows; rollback partial migration failure according to the explained extension method.

**Check:** All required tables exist with expected relationships; duplicate logical IDs are rejected; queries return typed records. Reopening does not reset stored history.

**Save:** Save schema diagram/table descriptions, actual schema inspection output and migration test logs for MS2.

## T20 — Implement local data access, cache and encryption boundary

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** L5 pp.19–25; E4 pp.24–32. G02/G07 must be resolved for encryption/advanced database behavior.

**Files/places:** data/local/*_source.dart; database_lock_service.dart; repositories local implementations.

**Write/do:**

1. Implement parameterized CRUD and model conversions. Cache categories/questions and load cached data when the network is unavailable.
2. Track cache usage by the settled offline-pool policy. Persist usage so restarting cannot immediately repeat an already used question.
3. Use indexes for setup pool selection, history and pending queue reads. Add real query checks rather than selecting every row for every screen.
4. After the G02 design is explained and selected, implement encrypted database/key lifecycle and inactive/resume behavior. Do not label ordinary sqflite or device sandboxing as database encryption.

**Check:** Cached content remains available after process restart; category exhaustion/reset follows the agreed rule; encryption/inactive tests have real evidence.

**Save:** Save cache/offline screenshots, inspection/query evidence and encryption checks. Record a blocked subtask if the G02 design is still technically unresolved; it remains required.

## T21 — Create the free Firebase project and initialize it

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** L6 pp.16–23; E5 pp.7–19; S5 pp.2–3.

**Files/places:** Firebase console; pubspec.yaml; generated lib/firebase_options.dart; main.dart; native app config.

**Write/do:**

1. Use your team Google/Firebase account or create one if needed; create a Firebase project for the actual Android application ID. Stay on Spark; do not enable billing/Cloud Functions.
2. Enable Email/Password Authentication and create Cloud Firestore. Quiz Arena requires Firestore, not the lab RTDB presence feature.
3. Follow the course Firebase CLI/FlutterFire configuration order, add the required course packages and initialize before runApp.
4. Keep deployment/admin credentials out of app code and screenshots. Record project/config ownership for your team.

**Check:** App starts with a real Firebase initialization; the registered Android app matches the built identifier. Sign-in provider and Firestore exist.

**Save:** Capture setup/service-enabled and initialized-app evidence without credentials. Commit actual generated app config according to your repo policy, never service-account keys.

## T22 — Connect authentication, recovery, guest mode and unique nickname

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** L6 pp.24–32; E5 pp.20–38; E3 pp.11–18. G03 covers atomic nickname uniqueness.

**Files/places:** auth_repository.dart; profile_cloud_source.dart; player_local_source.dart; auth_view_model.dart; auth views.

**Write/do:**

1. Wire login/registration forms to FirebaseAuth with validation, busy/error states and safe navigation. Connect password-recovery to the course reset method.
2. Apply the chosen trimmed/case-normalized nickname policy and 3–15 range. A UI availability lookup alone cannot guarantee uniqueness under simultaneous registration; use the G03 atomic reservation extension after explaining it.
3. Define guest local identity and allowed offline features; gate remote friend/ranking/share actions behind account sign-in. Decide how local guest history behaves after account upgrade.
4. Load returning profiles by UID and prevent Back returning to the auth form after successful login.

**Check:** New, returning, invalid-credential, duplicate-name, recovery and guest paths work. Two concurrent registrations cannot both claim the same normalized nickname.

**Save:** Save MS2 success/error/guest screenshots and actual auth test logs; do not expose passwords or full personal emails.

## T23 — Wire Provider and repository-backed ViewModels

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** L9 pp.27–39; L5 pp.37–40; E4 pp.34–40.

**Files/places:** app.dart providers; view_models/; data/repositories/.

**Write/do:**

1. Create shared dependencies once, provide them above the routes that need them and inject repositories into ViewModels.
2. Use Consumer/watch for rendering, select/Selector for narrow values and read in callbacks; call notifyListeners when state changes.
3. Move setup, auth, theme and draft state out of screen data-access code. Give the active game session stable ownership across orientation and route rebuilds.
4. Represent loading/error/empty/data separately; dispose owned controllers/listeners/services at the correct owner boundary.

**Check:** Views contain rendering and intent callbacks, repositories select data sources, and ViewModels contain no hard-coded API configuration or raw SQL.

**Save:** Update the architecture/dependency diagram and state-owner list. Commit and test one wired feature at a time.

## T24 — Implement the configured Dio client and four interceptors

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** L4 pp.44–45; E3 p.34 introduce Dio/interceptors only. Explain G01 and verify the actual API/client behavior before detailed implementation.

**Files/places:** config/environment.dart; trivia_api_client.dart; trivia_exceptions.dart; data/api/interceptors/.

**Write/do:**

1. After explaining the G01 extension and verifying the actual API/client documentation, read dev/prod settings via --dart-define and build one Dio with base URL, timeouts and default headers.
2. Implement dev-only logging, token attachment/recovery, typed error mapping and spaced retry/backoff as separate testable interceptors.
3. Separate trivia session token from Firebase auth tokens. Avoid token-recovery recursion/deadlock and duplicate requests; define max retries and concurrent token-refresh behavior.
4. Verify API response codes even for HTTP-success responses. Never assume the required header interceptor name proves the service expects a token in an HTTP header.
5. Test with fake client/clock responses once G06 is explained and the test setup is established: token fetch, invalid/exhausted token, rate limit, timeout, server error and retry exhaustion.

**Check:** All API calls use the same client; prod logging is off; retry limits are bounded; response-code failures become understandable typed messages.

**Save:** Save sanitized request/config examples, a token-recovery sequence and rate-spacing test results for MS2 and your HTTP analysis.

## T25 — Fetch categories/questions, decode and cache

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** L4 pp.40–50; E3 pp.35–44; E4 pp.27–32. Exact service encoding/token protocol requires G01.

**Files/places:** trivia_api_source.dart; trivia_question.dart; trivia_repository.dart; trivia_local_source.dart; setup_view_model.dart.

**Write/do:**

1. Replace setup fixture categories with repository-loaded API categories, backed by SQLite. Show waiting/failure/empty/retry states.
2. Request the selected count/category/difficulty in the documented encoded format and multiple-choice shape yielding four options.
3. Decode question and all option strings in the model layer; preserve the correct-answer identity when ordering/shuffling choices. Cache immutable question snapshots.
4. When offline, select from the persisted eligible unused category pool. Show insufficient-cache feedback rather than silently violating the chosen count/rules.

**Check:** Accents/symbols render correctly, options stay paired with their correct flag, and previously loaded data is playable offline without repeats before exhaustion.

**Save:** Save live/cached setup screenshots, original-versus-decoded fixture examples and an offline pool-use log. Keep live API calls spaced; use mocks for tests.

## T26 — Implement the app-managed durable sync queue

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** L5 pp.15–22; E4 pp.20–32 teach local storage; E5 pp.29–30 illustrate Firestore cache behavior, which is insufficient alone here. G03/G07 cover durable sync details.

**Files/places:** match_repository.dart; pending_score_local_source.dart; sync_coordinator.dart; pending_scores table.

**Write/do:**

1. Finalize local match/answers and enqueue upload intent atomically in SQLite. Give each logical operation a stable ID that survives retries/restarts.
2. Replay eligible pending items after a successful reconnect/resume trigger; retain retry count, attempt time and errors. Do not delete an item before remote acknowledgement.
3. Use the same remote document/operation identity on retries. Handle “server committed but acknowledgement was lost” without a duplicate score.
4. Queue offline pack/profile edits too using typed payloads or explained additional queue design; pending_scores alone must not make other offline edits disappear.

**Check:** Finish offline, force-close, reopen and reconnect: the result uploads once; pending state remains inspectable. Simulate lost acknowledgement and repeat replay.

**Save:** Save local queue rows before/after reconnect and duplicate-write tests. Describe actual trigger/acknowledgement behavior for the MS2 report.

## T27 — Connect Firestore shared features and access rules

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** L6 pp.29–32,40–42; E5 pp.51–56. G03/G05 cover atomic constraints and notification sending.

**Files/places:** cloud sources; repositories for profiles, rankings, challenges and packs; firebase/firestore.rules and actual indexes.

**Write/do:**

1. Define cloud document IDs and ownership before writing. Keep profiles and ranking entries keyed stably; challenge stores exact question snapshots/options/correct mapping for both players.
2. Connect sent/received challenge lists, shared-pack browse and global/weekly ranking views to repository streams/queries.
3. Enforce who can edit each profile/pack/challenge and validate accepted values. Implement unique nickname/first completed attempt/weekly best with the explained atomic strategy; client-only checks are insufficient.
4. Use the minimum indexes required by actual queries. Do not add paid server code or service credentials inside Flutter.

**Check:** Two signed-in accounts see the intended shared records; one cannot edit the other profile or overwrite an accepted challenge attempt.

**Save:** Capture two-device data views and rules rejection evidence. Commit versioned rules/index definitions matching the deployed behavior.

## T28 — Verify schema, rules and synchronization before MS2

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** L5 pp.18–22; E5 pp.53–58; LC pp.4–9.

**Files/places:** test cases, schema/rules, repository and queue implementations.

**Write/do:**

1. Run fresh-install, reopen and migration scenarios. Verify foreign-key/index design and cache-first queries.
2. Exercise failed upload, restart during pending sync, duplicate acknowledgement/retry and two-account ownership rejection.
3. Verify nickname race, first-completion challenge constraint and best-weekly update conflicts with the explained G03 conflict tests.
4. Repeat rotation/inactive handling around database/sync work; inspect real logs for failures, not just screen success messages.

**Check:** Core persistence/cloud invariants hold; unresolved failures are documented and fixed or explicitly block the milestone.

**Save:** Record real test IDs/results, exact build/commit and sanitized logs. Prepare MS2 screenshots only after these checks.

## T29 — Capture MS2 integration evidence and test scenarios

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** Project MS2 instructions; 08-test-plan.md; 09-evidence-and-reporting.md.

**Files/places:** evidence/MS2/; docs/test-cases.md; docs/api-observations.md; docs/reports/MS2.docx.

**Write/do:**

1. Capture auth, all populated routes, API categories/questions, SQLite cached records and own pending queue before/after replay.
2. Add sanitized proof of environment configuration, all four interceptor roles and error/retry handling. Include schema, relationships, indexes and encryption evidence.
3. Write test scenarios with inputs/actions/expected outcomes; clearly distinguish cases executed from those only planned. Copy actual Dart code per course instructions.

**Check:** MS2 report evidence can be traced to real running integrations and the associated source files/commit.

**Save:** Save screenshots, code listing inventory and scenario table, including known limitations rather than hiding gaps.

## T30 — Write, export and submit MS2

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** Project second milestone and tag requirements.

**Files/places:** docs/reports/MS2.docx and MS2.pdf; Git tag MS2.

**Write/do:**

1. Write the integration/navigation explanations in your own words and include actual code, screenshots and test scenarios.
2. Check the PDF against the MS2 gate: all pages reachable with content, configured Dio/four interceptors, sign-in and database integration.
3. Commit/tag/push the actual version, submit PDF and verify the submission receipt.

**Check:** PDF opens and matches the tagged source; integrations are demonstrable rather than mocked layout claims.

**Save:** Keep Word/PDF, tag/activity screenshots and submission receipt. Update tracker with remaining final-delivery tasks.
