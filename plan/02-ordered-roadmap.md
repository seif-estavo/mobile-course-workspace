# Ordered implementation roadmap

Checkboxes track verified work. Dependencies are intentional: first establish working layouts, then make data durable, then add external services and gameplay. Record unresolved decisions early instead of discovering them at submission.

## Stage A — First milestone

| Order | Task | Depends on | Finished when |
| ---: | --- | --- | --- |
| 1 | T01 Record team, deadlines, requirement decisions and gaps | — | Tracker and questions ready; no invented dates |
| 2 | T02 Check Flutter/Android tools and boot emulator | T01 | flutter doctor checked; emulator starts |
| 3 | T03 Create and run quiz_arena Flutter project | T02 | Default app runs on emulator |
| 4 | T04 Start real Git history/private remote | T03 | Initial authored commit pushed; instructor access arranged |
| 5 | T05 Establish layers and app shell | T03 | App launches through planned entry/shell |
| 6 | T06 Build Material 3 theme and persist choice | T05 | Light/dark survive restart; G04 settled |
| 7 | T07 Build static splash and auth forms | T06 | All auth/guest paths visible; splash animates |
| 8 | T08 Build Home component tree | T07 | Four modes, daily challenge and streak visible |
| 9 | T09 Build Game Setup and validators | T08 | Category/difficulty/count and 2–4 names layout works |
| 10 | T10 Build Question layout and responsive options | T09 | One column / 2×2 with same draft state |
| 11 | T11 Build Results and Review layout | T10 | Score and per-question review visible |
| 12 | T12 Build ranking/profile/history/challenge/settings views | T11 | Every specified section reachable |
| 13 | T13 Build pack list/editor layouts | T12 | Four options and one correct selector present |
| 14 | T14 Wire all routes and theme-driven styling | T07–T13 | Complete navigation sweep; no dead routes |
| 15 | T15 Check forms, rotation and both layout sizes | T14 | Entered data/state survive; UI evidence ready |
| 16 | T16 Capture MS1 screenshots and component inventory | T15 | Both themes/layouts documented per screen |
| 17 | T17 Write/export/check/submit MS1, tag MS1 | T16 | PDF accepted in course submission system |

Continue parallel **human** work on requirements clarification and your own research notes; implementation remains ordered here. Human team allocations belong in the tracker.

## Stage B — Second milestone

| Order | Task | Depends on | Finished when |
| ---: | --- | --- | --- |
| 18 | T18 Define data models, contracts and fixtures | T17 | Typed models and repository interfaces agreed |
| 19 | T19 Write versioned SQLite schema/migrations | T18 | All eight tables and constraints work; upgrade checked |
| 20 | T20 Implement local repositories/cache/encryption | T19 | Queries/cache usable; encryption gap resolved |
| 21 | T21 Create Firebase project and enable services | T17; G05 reviewed | Free-plan Auth/Firestore initialized |
| 22 | T22 Implement auth/guest/profile/unique nickname | T18,T20,T21 | Login, reset, return-user and guest routes work |
| 23 | T23 Connect Provider and repository-backed ViewModels | T18,T20,T22 | Shared state ownership stable across routes/rotation |
| 24 | T24 Configure dev/prod Dio and four interceptors | T18; G01 explained/verified | Single client, testable token/retry/errors/logging |
| 25 | T25 Fetch/decode/store categories and questions | T20,T23,T24 | Live setup data and encoded model decoding work |
| 26 | T26 Implement durable offline change queue | T19,T20,T22,T23 | Local changes survive process stop; replay is idempotent |
| 27 | T27 Connect Firestore rankings/challenges/packs | T22–T26; G03 design established | Own/remote data paths work with access rules |
| 28 | T28 Review SQLite/cloud rules and integration scenarios | T19–T27 | Migration, duplicate-write and ownership checks pass |
| 29 | T29 Capture MS2 evidence and write test scenarios | T28 | Live/offline/auth/database proof and code inventory ready |
| 30 | T30 Write/export/check/submit MS2, tag MS2 | T29 | All required MS2 integration truly present; PDF submitted |

Gameplay states can be implemented with local fixtures once T18–T23 are stable; only claim the MS2 features that actually work. Blocking gaps must be resolved for the related milestone gate.

## Stage C — Final delivery

| Order | Task | Depends on | Finished when |
| ---: | --- | --- | --- |
| 31 | T31 Implement solo game state, clock and scoring | T23,T25,T26; D01,D02 | One complete match finalizes exactly once |
| 32 | T32 Implement lifelines and answer review | T31 | Correct 50/50, skip, timeout and saved answers |
| 33 | T33 Implement pass-and-play | T31,T32; D06 | 2–4 players complete turns fairly |
| 34 | T34 Implement remote challenges on two devices | T27,T31,T32; G03,D04 | Exact question set, first completion, comparison |
| 35 | T35 Implement global/weekly rankings, daily challenge and streak | T26,T27,T31; D03,D07 | Weekly best and daily/streak rules verified |
| 36 | T36 Implement pack authoring/edit/share/offline play | T27,T31,T32 | Validated pack lifecycle and permissions work |
| 37 | T37 Complete profile/history/accuracy/settings | T31–T36; G08 | Real history, correct aggregates and saved settings |
| 38 | T38 Add TTS and voice commands to main screens | T14,T31–T37 | Voice reads/answers/navigates with guards |
| 39 | T39 Implement all notifications and tap routes | T34,T35; G05 architecture established | Every event and app-state case tested |
| 40 | T40 Complete mocked unit/widget/integration suites | Start after T18; G06 setup established | Required cases pass without live API |
| 41 | T41 Package unattended adb test runner | T40; G06 setup established | Fresh scripted run installs, tests, logs and returns status |
| 42 | T42 Full regression, evidence and bug triage | T38–T41 | Ready build, truthful scoreboard, final screenshots |
| 43 | T43 Finish your report; record/upload two-minute demo | T42 | Report has all sections and working unlisted video link |
| 44 | T44 Tag/package/verify/individually submit; rehearse group demo | T43 | Every deliverable checked and each upload confirmed |

## Tests and evidence are continuous

T40 is the completion gate for tests, not permission to postpone all testing until the end. After the models/repositories/ViewModels/interceptors exist, add their corresponding tests alongside them once G06 is explained and the test setup is established. Every task includes a manual check and an evidence instruction. Log bugs when found and update the test scoreboard when a case actually runs.

## Gates that cannot be waived by a checkbox

MS1 needs complete layout evidence, both themes and sizes. MS2 needs the actual configured/intercepted client, authentication and database integration. Final needs every requirement, including encryption, own SQLite queue, mocked tests and notification routes. A heading in a report does not replace functionality. Missing-course topics remain requirements; explain necessary extensions before implementing them. Unresolved technical designs or product semantics can still block an affected gate.
