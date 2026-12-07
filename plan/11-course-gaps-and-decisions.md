# Course coverage, necessary extensions and open decisions

The user's latest instruction permits going beyond the slides **when needed, provided the assistant says so**. Use the taught technique first. Before implementing an extension, state “Beyond the slides”, identify the requirement it serves, explain the smallest extra concept and show how it fits the existing course design. Do not ask again for generic permission already given. Ask the instructor/user only for missing requirement semantics or genuinely unavailable account information.

This plan does not fetch external tutorials, specify unverified API response codes/rate intervals or prescribe arbitrary third-party packages. Those facts must be checked against authoritative current documentation when implementing the related extension. The project-specific schema/component names are ordinary application of taught patterns; the table below distinguishes additional implementation techniques.

## Gaps and extension notices

| ID | Required item | Closest supplied pages | What is beyond the worked slides | When to explain/use |
| --- | --- | --- | --- | --- |
| G01 | Environment config, four Dio interceptors, token/retry/error handling and encoded OpenTDB data | L4 pp.40–45; E3 pp.34–40 | --dart-define parsing, full interceptor lifecycle/order, bounded concurrent token recovery, actual API token transport/codes/encoding/rate limit | T18/T24–T25; use actual API docs and chosen Dio version docs when implementing |
| G02 | SQLite encryption while inactive | L5 p.25 (secure secrets); LC pp.4–9 (lifecycle) | Encrypted SQLite storage, secure key lifecycle and safe database close/reopen around inactivity | T19–T20; choose smallest compatible free Android-emulator solution after explaining distinction from encrypted preferences |
| G03 | Durable sync, atomic unique nicknames, exactly-once contribution, first challenge completion and weekly best | L5 pp.19–22; L6 pp.29–32,40–42; E5 pp.53–56 | Durable replay protocol and cloud atomic conditions/transactions/rules protecting cross-document invariants; device/server clock trust | T22,T26–T28,T34–T35; settle first/best semantics first |
| G04 | Strict theme-only spacing, Material 3 details and responsive layout selection | L3 pp.29,39–43,48–51; L4 pp.15–17 | A theme-connected custom spacing mechanism and concrete constraint/orientation breakpoint selection are not worked through in supplied examples | T06/T10; keep the extension small and keep values out of widgets |
| G05 | Notification delivery for friend events, scheduled reminders and notification deep links | L6 pp.37–39; L3 pp.52–58 | Background/terminated delivery, local scheduling, Android permission handling, tap routing and a trusted sender without Cloud Functions | Start design at T01/T21; implement T39 after resolving delivery architecture |
| G06 | Unit/widget/integration tests, mocks and unattended adb script | L9 title promises testing but body ends at state management; E7 pp.4–23 are solved exercises | Flutter test APIs, fixtures/fakes, fake time, emulator/service isolation, integration runner and bash/PowerShell/adb orchestration | Establish when T18 begins; add tests alongside features, finish T40–T41 |
| G07 | Eight-table migrations, relationships, transactional finalization and query/index proof | L5 pp.15–22; E4 pp.20–32 | Versioned multi-table upgrades, foreign-key setup/constraints, transactions, crash consistency and migration fixtures | T19–T20/T26; retain taught sqflite/model conversion structure |
| G08 | Profile accuracy charts | L3 UI/theme and L4 list/grid pages | No worked chart implementation in supplied PDFs | T12 design/T37 implementation; choose a minimal free solution and label the extra technique |

### Notification design question to resolve early

Receiving FCM in Flutter is not the same as having a trusted process that sends friend-event pushes. Shipping a service-account key in the app is unacceptable. A Firestore listener that shows a local notification while the app runs does not establish delivery when terminated. Local schedules can cover reminders, but friend events still need a justified delivery design under “Spark, no Cloud Functions, no paid services”.

Investigate a compatible free architecture and clarify the instructor's expected app states. If only foreground friend-event notifications are accepted, record that explicitly; otherwise do not silently downgrade the requirement. This is a genuine feasibility/interpretation question, not a reason to omit the requirement.

## Product and grading decisions

Record answers in the tracker and `quiz_arena/docs/decisions.md` when it exists. Use an explicit provisional value only when the user chooses one; this plan supplies no fake official scoring constants.

| ID | Decide before | Question |
| --- | --- | --- |
| D01 | T18/T31 | Scoring formula: base points, time bonus, rounding/clamping, streak multiplier, timeout/skip effects and tie rules. Keep the formula deterministic and version it. |
| D02 | T10/T31 | Time per question; time during TTS; background policy (continue/pause/forfeit); resume/process-death behavior; lifeline limits. Rotation must always preserve state/time. |
| D03 | T19/T35 | Global ranking: total points or best match? Weekly best: which scores are eligible/comparable, timezone, week start/end, delayed offline uploads and time-tie policy? |
| D04 | T27/T34 | “First completed”: first server-accepted completion or earliest real completion including offline? Can both participants play once? How compare different time/score results and handle ties? |
| D05 | T20/T25 | Offline no-repeat scope: device/category versus player/category; difficulty filtering, pool expansion/exhaustion and what counts as used when a game is cancelled. |
| D06 | T09/T33 | Pass-and-play: 2–4 players, same set or different sets, handoff privacy, turn order, shared/per-player lifelines and tie presentation. |
| D07 | T08/T35 | Daily challenge owner/source and shared identity; day/timezone; what qualifies for a streak; when streak-warning/daily reminders fire. |
| D08 | T22 | Nickname trim/case/Unicode policy; guest identity and permissions; guest-to-account history merge; auth email verification expectations if any. |
| D09 | T27/T36 | Pack edit/version/share permissions and offline conflict rules; existing downloaded/shared/challenge snapshots after pack edits. |
| D10 | T38/T39 | Main-screen voice vocabulary; ambiguous answer behavior; notification target/auth-required handling; reminder opt-in and Android states expected. |
| D11 | T01/T41 | Team OS/shell, emulator/device versions, unattended test provisioning, two-device runner arrangement and offline API mocking boundaries. |
| D12 | T04/T17/T44 | Group/student IDs, private repo/instructor access, actual dates, LMS/Teams destination and final tag spelling (proposal: FINAL_DELIVERY alongside MS1/MS2). |

## Scope that should not grow

Quiz Arena does not need the sensor/shake/map/WebView features just because they appear in other course labs. Do not add presence/RTDB from Lab 5 unless a real project requirement needs it. Provider satisfies the shared-state requirement; also adding Bloc is unnecessary. Use MVVM layers requested by the specification without turning a student game into an unrelated architecture exercise.

## Current authorization

Necessary extensions are authorized with advance notice. The notice is explanatory, not a new approval flow. Unresolved product semantics may still require a question, but independent taught work can continue. No implementation, cloud deployment, account creation, video upload or submission has been performed by producing these plan files.
