# Quiz Arena requirements register

Source: the user-supplied Major Task Option 2 specification V1.0 and common requirements/rubric. IDs below are local tracking labels. The specification remains authoritative; no requirement is removed because teaching material is missing.

## R1 UI — 2 marks

- [ ] At least seven screen groups, covering every feature; additional screens are allowed.
- [ ] Splash/authentication: logo and loading animation, login, registration, password recovery, guest mode.
- [ ] Home: daily challenge, current streak, solo/pass-and-play/friend/custom-pack modes.
- [ ] Setup: categories from the API, difficulty, question count, 2–4 unique player names for pass-and-play.
- [ ] Question: question text, exactly four answer options, countdown, score, 50/50, skip.
- [ ] Results/review: final score, all responses, correct answers and time taken.
- [ ] Leaderboards/profile: global and weekly rankings, sent/received challenges, accuracy charts, match history, profile/settings.
- [ ] Packs: create, edit and share custom question packs.
- [ ] Material 3 light/dark themes; saved choice restored next launch.
- [ ] Widget colors, text styles and spacing come only from the theme. Decide a course-supported way to represent spacing; see G04.
- [ ] Phone: one-column answers. Tablet or landscape: 2×2 answers.
- [ ] Rotation preserves game state, timer and entered form data.
- [ ] Voice commands available on the main screens, beyond just the Question screen.

## R2 REST and cloud — 2 marks

- [ ] Open Trivia Database: category, question and session-token operations.
- [ ] One configured Dio client for API operations.
- [ ] Dev/prod environment values selected using --dart-define: base URLs, timeouts and default headers; no configuration literals in screens/ViewModels.
- [ ] At least four interceptors: logging (dev only), header/token, API/Dio error mapping, retry with backoff.
- [ ] Header/token interceptor obtains a trivia session token, attaches it to question requests and recovers automatically when the API reports missing/used-up token. Verify actual token transport with verified API documentation; do not assume it is an HTTP Authorization header.
- [ ] Retry/rate-limit handling spaces requests, respects API limits and handles timeout/server failures. Verify the API's actual timing/codes before choosing constants.
- [ ] Request an encoded question format and decode in the model layer, including question/answer text. Avoid double decoding.
- [ ] API data cached in SQLite for offline reuse.
- [ ] Firebase Authentication and Cloud Firestore on Spark; no Cloud Functions or paid Blaze.
- [ ] Firestore: profiles, global/weekly rankings, friend challenges containing the exact question set, shared packs.
- [ ] Offline changes written to SQLite and a durable pending queue; the app uploads on reconnection. Firestore's own cache alone is insufficient.
- [ ] Literature review: client–server communication in mobile games, REST, token-based sessions, rate limiting and leaderboard design.
- [ ] Analyze REST/HTTP as used by this API, using sources and observations you record yourself.

## R3 SQLite and state — 2 marks

- [ ] Required tables: players, categories, cached_questions, question_packs, pack_questions, matches, match_answers, pending_scores.
- [ ] Correct relationships, useful indexes and efficient main-screen/report queries.
- [ ] Offline questions do not repeat within a category until its cached pool is exhausted. Scope across difficulty/players must be settled in D05.
- [ ] Own conflict strategy implemented, tested and justified.
- [ ] Retrying a score upload after a lost acknowledgement does not count twice.
- [ ] Only the first completed attempt at the same challenge counts for a player.
- [ ] Retain each player's best weekly score; decide week boundaries and comparison in D03/D04.
- [ ] Database encrypted when app is inactive. Plain SQLite or encrypted preferences do not establish this requirement; see G02.
- [ ] Provider or Bloc state management. Plan default: Provider, because L9 pp.27–39 give a complete course walkthrough.

## R4 Quality — 1 mark

- [ ] TTS reads question and all four options.
- [ ] Speech recognizes A, “option B”, and answer text; handle ambiguity and unavailable recognition.
- [ ] Notifications: incoming friend challenge, challenge result ready, daily reminder, streak about to end.
- [ ] Tapping each notification opens the related screen; preserve route intent across sign-in if necessary.
- [ ] MVVM: views → ViewModels → repositories → REST/Firebase/SQLite data sources.
- [ ] Nickname: 3–15 characters and unique, with case/whitespace policy settled first.
- [ ] Pass-and-play names unique; player count 2–4.
- [ ] Question count 5–50.
- [ ] Custom question: nonempty question text; four different, nonempty options; exactly one correct answer.
- [ ] Validation at input and persistence boundaries, including invalid saved/server data.

## R5 Automated tests — 2 marks

- [ ] Unit tests for API models/decoding, repositories, ViewModels, interceptors and game logic.
- [ ] Mock API: tests work without the internet.
- [ ] Scoring: correctness, time bonus, streaks.
- [ ] 50/50: exactly two wrong options removed; correct option retained.
- [ ] States: setup → playing → finished, including invalid transitions.
- [ ] Challenge comparison and tie rule.
- [ ] Token recovery from invalid/expired or exhausted session.
- [ ] Widget tests and integration tests for main workflows.
- [ ] Required example: solo start → all answers → saved match history + durable pending leaderboard score.
- [ ] Test-case list in project document, actual results scoreboard.
- [ ] Bash or PowerShell entry script; uses adb to install/run required device work, invokes every test suite, creates logs without human interaction and exits meaningfully on failure.
- [ ] Complete test package, environment/setup instructions and README. No interactive permission taps during the scripted run.

## R6 Documentation and QA — 1 mark

- [ ] Introduction and functionality/user guide.
- [ ] Student-written survey of similar apps with comparative advantages/disadvantages.
- [ ] Student-written literature review with at least 15 cited references.
- [ ] UI design: detailed page descriptions and actual screenshots.
- [ ] Code description and navigation scenarios.
- [ ] Test plan and test-case scoreboard.
- [ ] Known bugs, including unresolved limitations.
- [ ] GitHub activity report: real history screenshot and private repository URL; give instructor viewing access.
- [ ] Work statement: each member's contributions, matching commits and presentation.
- [ ] Unlisted YouTube link to a two-minute final demo video.
- [ ] Git tags for MS1, MS2 and Final Delivery; final tag spelling recorded consistently in D12.

## Milestone submissions

| Stage | Required delivery | Gate |
| --- | --- | --- |
| MS1 — not graded | Full Dart layout for all pages, both themes and phone/tablet layouts; Dart code in Word, page screenshots and components for each layout; convert to PDF and submit to LMS/Teams if instructed | T17 |
| MS2 — not graded | Navigation and page content, configured Dio/interceptors, Firebase sign-in, database integration; Dart code in Word, layout screenshots and test scenarios; PDF to LMS/Teams if instructed | T30 |
| Final | Fully functioning R1–R6 and all individual uploads below | T44 |

Do not present fixtures as live API/Firestore integration. A milestone is ready only after the corresponding features, evidence and document are complete.

## Final individual uploads and group demo

Every student uploads their own copy of all required deliverables, even for a shared group project:

- [ ] Final project report PDF.
- [ ] Zipped project folder.
- [ ] Android APK named `grp_num_std_name.apk`, replacing group/student placeholders appropriately.
- [ ] Test package: chosen shell script, test environment/files and README; logs included as evidence.
- [ ] Two-minute unlisted YouTube demo; its link in the report.
- [ ] All group members attend the scheduled demonstration together; each presents their own work.

## Course rules to plan around

Groups have at most five members. No paid services/API plans or extra hardware. App runs on the Android emulator; friend challenges need two emulator instances or emulator + phone. Start real Git commits from the beginning and continue through development; a single/few last-minute commits fail the version-control requirement. Use a private online repository and give instructor access.

The supplied document states that plagiarism or AI-generated code/report content results in zero; an AI-generated app survey receives zero for R6. Use this plan as a checklist, write the app and report yourself, and follow the instructor's policy on study assistance. The plan does not supply report prose, a survey, fake references, fabricated results or final project code.

Final submission up to three days late: 50% deduction; more than three days: zero. Missing the group demo or failing to demonstrate understanding in technical questioning can result in zero. Record actual deadlines/demo dates in the tracker.

Team score: R1 2 + R2 2 + R3 2 + R4 1 + R5 2 + R6 1 = 10. Individual: own contribution 1 + demonstration 1.5 + technical questions 2.5 = 5. Total per student 15.
