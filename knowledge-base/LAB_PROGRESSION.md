# Cumulative lab progression

S = lab sheet in `labs`; E = explanatory slides in `labs-explain`; L = lecture in `lecs`. All numbers are physical PDF pages. [The source index](PAGE_INDEX.md) resolves each ID to its full filename.

## Lab 1 — Dart and environment

| Work | Sheet | Explanation | Lecture |
| --- | --- | --- | --- |
| Flutter SDK, tools, emulator and first run | S1 pp. 2–6 | E1 p. 4 covers Dart execution, not the full Flutter installation | L3 pp. 10–17 |
| Variables, enum, Runes, constants, Set and Map | S1 p. 7 | E1 pp. 7–18 | L2 pp. 9–14, 22 |
| Functions, named/default parameters, arrows and if/else | S1 p. 8 | E1 pp. 20–26 | L2 pp. 15–16, 22 |

Work in small Dart exercises first. S1 p. 7 uses two spellings for the map key; see the source notes.

## Lab 2 — First screens

| Task | Sheet | Explanation | Course method |
| --- | --- | --- | --- |
| 1: Start screen | S2 p. 3 | E2 pp. 7–16 | MaterialApp, Scaffold, badge, Column, Text, ElevatedButton |
| 2: Light/dark themes | S2 pp. 3–4 | E2 pp. 39–49 | App-level ThemeMode State, setState, callback passed to StartScreen |
| 3: List screen and navigation | S2 p. 4 | E2 pp. 18–26 | List of Maps, ListView.builder, Card/ListTile, Navigator.push |
| SafeArea guidance | S2 p. 5 | E2 pp. 27–31 | Protect the Scaffold body from system insets |
| Try go_router | S2 p. 5 | E2 pp. 32–38 | Routes, MaterialApp.router, go versus push |

Base flow: Start → Directory. E2 teaches Task 3 before Task 2 and calls theming bonus; the sheet lists Task 2 as an ordinary task. Keep that distinction visible.

## Lab 3 — Forms and live data

| Task | Sheet | Explanation | Course method |
| --- | --- | --- | --- |
| 1: Sign Up State, key and controllers | S3 p. 3 | E3 pp. 7–10 | Own objects in State and dispose them |
| 2: Validated fields | S3 p. 3 | E3 pp. 6, 10–15 | Form and TextFormField, validator returns null/error |
| 3: Reusable Validators | S3 p. 3 | E3 pp. 16–17 | Static validator functions |
| 4: Validate and rewire Start | S3 p. 4 | E3 pp. 18–20, 23 | Validate before push; pass the name |
| 5: Welcome and Directory connection | S3 p. 4 | E3 pp. 19–23 | Constructor data, Navigator.push |
| Async prerequisite | — | E3 pp. 25–31 | Future, async/await, try/catch |
| 6: Dio and model | S3 p. 5 | E3 pp. 34–38, 42 | Typed model and factory fromJson |
| 7: Fetch and render | S3 pp. 5–6 | E3 pp. 39–44 | initState → async fetch → setState → ListView.builder |
| 8: Safe network images | S3 p. 6 | E3 pp. 45–48 | Reusable Image.network widget with loading/error builders |
| Explanation bonus: WebView | Not a numbered sheet task | E3 pp. 50–54 | Controller in initState and WebViewWidget |

Flow becomes Start → Sign Up → Welcome → Directory. The sheet permits a different app topic/API but explicitly retains Dio + fromJson + ListView.builder. Read L4 pp. 46–50 separately for FutureBuilder; it is another demonstrated pattern, not a reason to change this lab's required loop.

## Lab 4 — Local persistence and MVVM

| Task | Sheet | Explanation | Course method |
| --- | --- | --- | --- |
| 1: Working favorites | S4 p. 3 | E4 pp. 6–9 | Set membership and a toggle callback |
| 2: Persist favorites | S4 p. 3 | E4 pp. 10–15 | SharedPreferencesAsync string list, load/save |
| 3: Saved-items screen | S4 p. 3 | E4 pp. 16–19 | where filter, list passed to constructor |
| 4: Cache full records | S4 p. 4 | E4 pp. 20–32 | SQLite table, row conversion, DBHelper, cache/network race guard |
| 5: Refactor into MVVM | S4 p. 5 | E4 pp. 34–40 | ChangeNotifier ViewModel and ListenableBuilder |
| Bonus: WithCache comparison | S4 p. 5 | E4 pp. 41–45 | Async initialization, synchronous cached reads and allowList |

Flow gains a saved-items screen from the Directory. L5 PDF pp. 39–40 supply the ViewModel/View examples referenced as printed slides 42–43. S4's cover calls the ViewModel a bonus, while its body numbers it Task 5 and E4 includes it in the main task sequence. Do not decide grading status from the cover alone.

## Lab 5 — Firebase

| Task | Sheet | Explanation | Course method |
| --- | --- | --- | --- |
| 1: Firebase setup | S5 pp. 2–3 | E5 pp. 7–19, 69 | Configure services and initialize before runApp |
| 2: Email/password auth | S5 pp. 3–4 | E5 pp. 20–26, 70 | Await auth, busy state, auth errors, route by profile existence |
| 3: Save profile | S5 p. 4 | E5 pp. 27–32, 71 | users/<uid>.set, server timestamp, queued write |
| 4: Live My Profile | S5 pp. 4–5 | E5 pp. 33–38, 72 | snapshots listener, mounted guard, cancel, logout |
| 5: Presence | S5 p. 5 | E5 pp. 39–47, 73 | RTDB .info/connected, onDisconnect first, app lifecycle |
| 6: Buddies and rules | S5 p. 6 | E5 pp. 48–59, 74 | Firestore records + RTDB status per row; enforce and demonstrate rules |
| Bonus 7: Chat | S5 pp. 6–7 | E5 pp. 60–64, 75 | Pair ID, ordered message stream, add, message validation, conversation rules |

Start → Auth when signed out. After auth, an existing profile goes to Welcome; a missing profile goes to Sign Up. Directory opens Profile and Buddies. Stop presence before sign-out, then return to Start. The source conflict about UserIdentity is recorded separately.

## Lab 6 — Sensors and location

| Task | Sheet | Explanation | Course method |
| --- | --- | --- | --- |
| 1: Sensor Lab | S6 p. 3 | E6 pp. 5–12 | Typed accelerometer and gyroscope StreamBuilders |
| Bonus 2: Calibration | S6 p. 3 | E6 pp. 13–19 | 50 samples, offsets, three saved doubles, five-second timeout |
| 3: Shake gesture | S6 p. 4 | E6 pp. 20–27 | Manual listener, magnitude, cooldown, route/dialog guards |
| 4: Nearby cafes | S6 p. 4 | E6 pp. 28–38 | Permission gates, timed fix, distance sorting, 100 m action threshold |

Profile opens Sensor Lab; Directory opens nearby places and reacts to shakes. Topic changes are permitted (bookstores instead of cafes, for example) while retaining the required sensor/location technique. Google Maps is demonstrated in L7 pp. 51–58 but has no widget task in the supplied S6 body. Camera/photo features are mentioned in S6's introduction without a corresponding supplied task.

## Lab 7 — Review and animation

Only E7 is supplied. E7 pp. 4–23 solve the StudyBuddy midterm: tracing UI, validators, State callbacks, cleanup, JSON fetching, navigation, derived totals and storage choices. E7 pp. 24–38 teach animation and ask you to add a useful animation to your own app.

| Feature | Explanation | Lecture |
| --- | --- | --- |
| Duration, curves, implicit versus explicit | E7 pp. 25–27 | L8 pp. 5–14, 19–20 |
| AnimatedContainer/Opacity/Scale/Switcher | E7 pp. 28–30 | L8 pp. 10–16 |
| TweenAnimationBuilder | E7 p. 31 | L8 p. 15 |
| Hero | E7 p. 32 | L8 pp. 25–26 |
| AnimationController and disposal | E7 pp. 33–34 | L8 pp. 19–24 |
| Apply one useful animation | E7 pp. 35–38 | Choose the matching demonstrated widget |

## Additional lecture coverage

L1 supplies introductory mobile/platform/Git context. L8 pp. 29–38 additionally cover TTS/STT and a guarded voice loop. L9 supplies shared-state selection, Provider and Bloc/Cubit implementation guidance; these do not become mandatory just because the project has several screens. See [Techniques](TECHNIQUES.md) for their exact pages.
