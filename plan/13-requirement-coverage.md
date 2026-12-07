# Requirement to task and evidence map

Use this as the final audit. Task IDs are in the three guide files; test IDs are planned cases in [08-test-plan.md](08-test-plan.md), not proof that tests already ran. The complete original-behavior checklist is [01-requirements.md](01-requirements.md).

| Requirement | Implementation tasks | Verification/evidence | Delivery |
| --- | --- | --- | --- |
| Splash logo/loading animation | T07 | MS1/final splash capture | MS1, final |
| Login/register/recovery/guest | T07,T22 | U22,I05; auth/guest/recovery screenshots | Layout MS1; live MS2/final |
| Home daily challenge/streak/modes | T08,T35 | U29; daily/streak/Home evidence | MS1, final |
| Setup live category/difficulty/count | T09,T25 | U03,U24; setup/API/cache evidence | MS1, MS2, final |
| 2–4 unique pass-and-play names | T09,T33 | U23,U32,I14 | MS1, final |
| Four answers/countdown/score | T10,T31 | U04–U06,U08–U09,W02,W05 | MS1, final |
| 50/50 and skip | T10,T32 | U07,W06; lifeline/skip review | MS1, final |
| Results/full review/time | T11,T31–T32 | I01,W12 | MS1, final |
| Global/weekly rankings | T12,T27,T35 | U21,I08; ranking screenshots | MS1, MS2, final |
| Sent/received exact-set challenges | T12,T27,T34 | U10,I06–I07 | MS1, MS2, final |
| Profile/history/accuracy/settings | T12,T37 | U29,U31,W12,I20; labeled chart/history | MS1, final |
| Create/edit/share packs | T13,T27,T36 | U25,U27,W07,I15 | MS1, MS2, final |
| At least 7 groups/all pages | T07–T16 | Complete screenshot/component matrix | MS1, MS2, final |
| Material 3 theme-only styling and spacing | T06,T14 | W04; style review, light/dark captures; G04 | MS1, final |
| Saved theme choice | T06,T37 | U31,I20, restart proof | MS1, final |
| Phone column/tablet-landscape 2×2 | T10,T15,T31 | W02–W03,I13, rotation clip | MS1, final |
| Entered data and timer survive rotation | T09–T10,T13,T15,T31 | W03,I13 | MS1/final |
| One Dio + env config | T24 | U16; sanitized config/client evidence; G01 | MS2/final |
| Four dev-log/token/error/retry interceptors | T24 | U11–U16; interceptor file/tests/logs | MS2/final |
| Actual API categories/questions/session tokens | T24–T25 | U01–U04,U11–U15; observed protocol | MS2/final |
| Rate spacing/token recovery/model decoding | T24–T25 | U01,U04,U12–U15 | MS2/final |
| SQLite cached responses/offline play | T19–T20,T25 | U17,U30,I02 | MS2/final |
| No repeat until category cache exhaustion | T20,T25 | U17,I02; persisted cycle log | MS2/final |
| Own offline SQLite change queue | T26,T36 | U18–U20,U27,I03–I04,I21 | MS2/final |
| Firebase Auth/Firestore Spark, no Functions/Blaze | T21–T22,T27 | I05–I10; console/rules evidence | MS2/final |
| Required shared cloud records | T27,T34–T36 | Two-account profile/ranking/challenge/pack evidence | MS2/final |
| Eight tables/relations/indexes/migrations | T18–T20 | U30,I11; schema/query/upgrade evidence; G07 | MS2/final |
| Duplicate score upload conflict | T26,T28 | U19,I04 | MS2/final |
| Only first completed challenge attempt | T27–T28,T34 | I07; D04/G03 | MS2/final |
| Best weekly score preserved | T27–T28,T35 | U21,I08 | MS2/final |
| Encrypted DB while inactive | T20,T28 | I12, actual file/inactive checks; G02 | MS2/final |
| Provider or Bloc | T23 | ViewModel/Provider wiring tests and explanation | MS2/final |
| MVVM repository/data-source layers | T05,T18,T23–T27 | Architecture/code review; U26 | All stages |
| Nickname 3–15 and unique | T07,T22,T27 | U22,I09, race/rejection evidence | Layout MS1; live MS2/final |
| All custom question validations | T13,T36 | U25,W07,I15 | MS1/final |
| TTS question/four options | T38 | I16; voice clip and option mapping | Final |
| STT letters/option text | T38 | U28,W09,I16 | Final |
| Main-screen voice commands | T38 | Per-main-screen command matrix and checks | Final |
| Challenge/result notifications | T39 | I17,I19; app-state matrix; G05 | Final |
| Daily/streak reminders | T35,T39 | I18; timing/preferences checks | Final |
| Tapping routes to related screen | T39 | W10,I19 | Final |
| Mandatory models/repositories/ViewModels/interceptor/core unit tests | T18 onward,T40 | U01–U32, real logs/scoreboard | Final |
| API mocked/no internet for tests | T24,T40 | Offline test run with deterministic fixtures | Final |
| Widget and workflow integration tests | T40 | W01–W12,I01–I22 | Final |
| Solo→answers→history+queue example | T31,T40 | I01 | Final |
| Unattended adb installation/tests/logs/script/README | T41 | I22; fresh-run log and deliberate-failure exit check | Final test package |
| Student app survey + literature 15+ refs/HTTP analysis | T01 onward,T43 | Own research/source log and report sections | Final report |
| UI/code/navigation/user guide/test plan/bugs | T16,T29,T42–T43 | Real screenshots, source inventory, case scoreboard | Milestone/final PDFs |
| Real Git history/private repo/instructor access/tags | T04 onward,T17,T30,T44 | History screenshots, working access, tags | Reports/repo |
| Per-member work statement | Throughout,T43–T44 | Contributions match commits and presentation | Final report/demo |
| Two-minute unlisted video + report link | T42–T43 | Recorded tested build; signed-out link check | Final report |
| Individual PDF/ZIP/renamed APK/test package uploads | T44 | Per-student artifact/receipt checks | Final LMS |
| Whole group demo and individual explanation | T44 | Rehearsal plus actual attendance/presentation | Scheduled demo |
