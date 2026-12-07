# MS1 guided layout tasks

Build and verify the layouts before connecting the live game. Each card is a small session; ask for guidance using its ID.

Read abbreviations resolve to exact files in [README](README.md#reading-key). Page numbers are physical PDF pages. File paths are relative to quiz_arena/ unless prefixed plan/. Gap and decision IDs resolve in [the gaps file](11-course-gaps-and-decisions.md).

## T01 — Record decisions before building

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** L1 p.20 (Git); project requirements in 01-requirements.md.

**Files/places:** plan/12-progress-tracker.md; later docs/decisions.md and docs/contribution-log.md.

**Write/do:**

1. Record group members, group number, actual milestone deadlines, demo date and submission destination. Assign a human owner and reviewer for each feature.
2. Read all gap IDs G01–G08 and decisions D01–D12 in the gaps file. Note the necessary extensions to explain before use; collect additional course material if available and continue independent taught UI tasks.
3. Select Provider as the provisional state choice. Decide which machine/shell is used for the required unattended test script.

**Check:** You can explain what each milestone requires and which decisions remain open. No required feature is silently removed.

**Save:** Enter decisions and owners in the tracker. Begin your own research log; no screenshot or final video needed yet.

## T02 — Check Flutter and launch an Android emulator

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** S1 pp.2–6; L3 pp.10–15.

**Files/places:** Installed tools and Android device configuration; no app file yet.

**Write/do:**

1. Check flutter doctor and the Android toolchain. Follow the lab setup for Flutter, Android SDK tools and emulator.
2. Boot an emulator and wait until Android is usable. Record its ID with flutter devices. Keep a second emulator available for T34.
3. Use the matching command section in 10-run-and-submit.md; do not treat uninstalled tools as a Dart code problem.

**Check:** Flutter identifies an Android emulator; the required Android toolchain is usable. Document platform-specific warnings accurately.

**Save:** Capture evidence/setup/T02_flutter_doctor.png and T02_android_emulator.png; keep device/tool version notes for reproducibility.

## T03 — Initialize your Flutter project and run it

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** L3 pp.12–17; S1 p.6.

**Files/places:** quiz_arena/ generated project, especially lib/main.dart and pubspec.yaml.

**Write/do:**

1. From the workspace run flutter create quiz_arena, then change into quiz_arena. Choose a stable Android application identifier before Firebase registration; record it.
2. Run the generated counter on the emulator before changing the template. Locate main, runApp, MaterialApp and the State class in the course example.
3. Keep the generated project structure intact; build your files gradually as later tasks need them.

**Check:** The generated app opens, reacts to its button and supports a hot reload. You know which folder Flutter commands run in.

**Save:** Capture evidence/setup/T03_first_run.png. Keep a brief note of tool versions and the successful run command.

## T04 — Start genuine version-control activity

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** L1 p.20. Git hosting/tag command details are process guidance; obtain help for commands not covered in your course.

**Files/places:** quiz_arena/.gitignore; private remote; docs/contribution-log.md.

**Write/do:**

1. Check whether this project or its parent is already a repository before initializing Git; choose one clear app repository root.
2. Review generated ignore rules so build caches, credentials and temporary logs are handled deliberately. Commit your authored starting state, then create/connect a private GitHub remote.
3. Arrange instructor read access. Agree meaningful commit messages; each member commits their own incremental work rather than one person impersonating the team.

**Check:** The app source is in a private remote with genuine initial history; remote access and ownership are known.

**Save:** Save a real activity screenshot after meaningful progress. Record repository URL and commit in the tracker; never fake commit dates.

## T05 — Create the app shell and first layered files

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** L3 pp.16,24–29,38; L5 pp.31,37–40.

**Files/places:** lib/main.dart; app.dart; views/home/home_screen.dart; theme/app_theme.dart.

**Write/do:**

1. Replace the demo with your own minimal app entry and MaterialApp shell. First show a simple Home Scaffold with an AppBar.
2. Move the Home view into its screen file and import it. Keep app-wide configuration separate from the screen.
3. Follow 03-file-structure.md when new files become necessary. Do not add network/database calls to build.

**Check:** Your minimal app compiles and opens Home. You can describe why the app shell and screen are separate.

**Save:** Commit the shell once it runs. Record files written and a short component list; this starts the MS1 code inventory.

## T06 — Create light/dark themes and saved theme choice

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** L3 pp.48–51; E2 pp.39–49; L5 pp.7–10; E4 pp.10–15. G04 covers strict theme-based spacing and Material 3 details.

**Files/places:** theme/app_theme.dart; theme/app_spacing.dart; data/local/preferences_source.dart; app.dart; later settings ViewModel.

**Write/do:**

1. Choose one palette and define light/dark ThemeData, text styles and component themes centrally. Use Theme.of(context) in views.
2. Define how spacing is retrieved from the theme after resolving G04; do not scatter EdgeInsets numbers or TextStyle literals throughout widgets.
3. Add a toggle and persist the chosen mode using the course SharedPreferencesAsync load/save method. Restore before or during startup without losing the preference.
4. Keep local theme state above screens; replace provisional ownership with the Provider settings ViewModel at T23.

**Check:** Toggle, close/reopen and verify the saved mode. Inspect several views in both modes for unreadable text and hard-coded styling.

**Save:** Take MS1 theme comparison screenshots. Record palette, type scale and spacing components in the component inventory; commit working theme persistence.

## T07 — Build splash and authentication layouts

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** L8 pp.10–16; E7 pp.28–30; L4 pp.22–34; E3 pp.7–18.

**Files/places:** views/splash/splash_screen.dart; auth/login_screen.dart, register_screen.dart, recovery_screen.dart; logic/input_validators.dart.

**Write/do:**

1. Splash: Center → Column containing logo/name and a simple implicit loading animation. Start animation once; avoid creating timers during build.
2. Login: Scaffold → SafeArea → scrollable padded Form with email/password fields, submit, recovery, register and guest actions.
3. Registration: nickname/email/password fields and validation messages. Recovery: email field and send action. Preserve controllers in State and dispose them.
4. For MS1 use clearly labeled local navigation/fixtures; do not claim Firebase authentication is working yet.

**Check:** Each form is reachable, the keyboard does not hide actions, empty input shows useful errors and back navigation works. Splash motion is visible.

**Save:** Screenshot splash/login/register/recovery states in the MS1 matrix. List Form, fields, controllers, buttons and animation component; commit layouts.

## T08 — Build Home from small components

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** L3 pp.37–44; L4 pp.10–17; E2 pp.18–21.

**Files/places:** views/home/home_screen.dart; widgets/mode_card.dart; home_view_model.dart later.

**Write/do:**

1. Use Scaffold → SafeArea → scrollable content. Top: greeting and current streak. Next: daily challenge Card with status and start action.
2. Add four ModeCard components: Solo, Pass-and-play, Challenge a friend and Custom pack. Arrange cards for the two layout sizes once the responsive mechanism is settled.
3. Expose profile, rankings/history, packs and settings entry points so required features are discoverable. Use fixture values until data wiring.

**Check:** All four modes are visible and tappable; content scrolls on a small phone; all text/colors/spacing use the theme.

**Save:** Capture Home phone/tablet and light/dark states. Record each card and its navigation target; commit the Home layout.

## T09 — Build Game Setup and input checks

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** L4 pp.22–34; E3 pp.7–18; L2 pp.12,22.

**Files/places:** views/setup/game_setup_screen.dart; widgets/category_selector.dart; player_names_editor.dart; input_validators.dart.

**Write/do:**

1. Build a Form with category, difficulty and question count, plus the selected mode summary. Categories are fixture items for MS1; T25 replaces them with API data.
2. For pass-and-play show 2–4 name fields with a distinct row for each player. Normalize names using the decision policy before checking duplicates.
3. Validate question count 5–50 and all required selections. Use a Stateful draft so changing layout or rotating does not erase input.
4. The start action validates and passes a draft to the Question route; no live scoring needed at this stage.

**Check:** Try counts 4,5,50,51; duplicate/blank player names; rotate while editing. Draft values remain intact and validation prevents invalid start.

**Save:** Capture setup phone/tablet and an error state. Save component/validator notes and commit the setup form.

## T10 — Build the responsive Question screen

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** L3 pp.29,33,39–43; L4 pp.15–17; L9 pp.14–21. G04 covers layout selection not fully demonstrated in supplied slides.

**Files/places:** views/game/question_screen.dart; widgets/answer_option_tile.dart; answer_options_layout.dart; timer_score_header.dart; lifeline_bar.dart.

**Write/do:**

1. Build a header displaying question number, countdown and score; below it show question text, answer area and 50/50 + skip actions.
2. Write one AnswerOptionTile displaying letter and text. Reuse four tiles in a one-column phone layout and a two-column/two-row tablet or landscape grid.
3. Give options stable IDs; preserve the same option mapping when orientation changes. Keep session/timer data outside the layout-building branch.
4. Use a fixture question with long text to test wrapping; later connect the same components to the GameViewModel.

**Check:** Four options fit and scroll appropriately on a small phone; landscape/tablet shows 2×2. Rotation preserves draft score/time/selection values.

**Save:** Capture both option layouts in both themes, including long text. Record Row/Column/GridView decisions; commit the screen.

## T11 — Build Results and answer Review

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** L4 pp.12–14; L3 pp.44,54–55; E3 pp.19–23.

**Files/places:** views/results/results_screen.dart; review_screen.dart; widgets/answer_review_tile.dart.

**Write/do:**

1. Results: summary Card for score, correct/total, accuracy and elapsed time, plus review/replay/Home actions.
2. Review: ListView.builder of AnswerReviewTile; each row shows question, chosen answer or timeout/skip, correct answer and time taken.
3. Pass a read-only fixture match snapshot through a constructor for MS1. Use a results data owner later; do not recompute from visible widgets.

**Check:** Every fixture answer appears once; wrong/timeout cases are clear; long text remains readable; replay/back/Home routes are predictable.

**Save:** Capture result summary and review rows in all MS1 layout/theme combinations; commit with the component inventory updated.

## T12 — Build leaderboards, profile, history, challenges and settings

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** L4 pp.12–14; L3 pp.38,48–55; L9 pp.22,32–35. G08 covers chart implementation.

**Files/places:** views/leaderboards/; views/profile/; views/challenges/; views/settings/; widgets/leaderboard_row.dart and challenge_tile.dart.

**Write/do:**

1. Leaderboards: selectable global/weekly view with rank/player/score rows. Challenges: sent/received lists and a details view showing status and exact-set match context.
2. Profile: nickname, real-data placeholders for accuracy and history, a chart area with axes/labels design, and settings actions. History uses a list with result detail links.
3. Settings exposes saved theme, voice, reminder preferences and sign-out/guest-upgrade context. Use distinguishable loading/empty/error designs.
4. Charts are a requirement; a static empty rectangle is only a draft, not final chart completion. Resolve G08 before the live chart.

**Check:** All specified sections have a real layout and route; narrow displays and long player names remain usable.

**Save:** Capture each page/section and one empty/error design. Include leaderboard/challenge/profile/history/settings/chart components in the MS1 inventory.

## T13 — Build custom pack list and question editor

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** E3 pp.7–18; L4 pp.12–17,22–34.

**Files/places:** views/packs/packs_screen.dart; pack_editor_screen.dart; widgets/pack_question_editor.dart.

**Write/do:**

1. Pack list: title/author/count plus create/edit/play/share actions according to ownership. Editor: pack title and a list of editable questions.
2. Each PackQuestionEditor contains question text, exactly four option fields and one correct-option selection. Add/remove question controls belong to the pack draft.
3. Validate trimmed nonempty text, four distinct nonempty options and exactly one correct choice. Preserve draft data across rotation and navigation decisions.
4. For MS1 share/save actions may be labeled previews; T36 makes persistence and sharing functional.

**Check:** An invalid/duplicate option cannot be accepted; a correct option is unambiguous; adding a question does not erase the previous question draft.

**Save:** Capture pack list/editor and validation examples for MS1; record each editor component and commit the draft UI.

## T14 — Wire every route and review styling

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** L3 pp.52–58; E2 pp.22–24; E3 pp.19–23.

**Files/places:** navigation/app_routes.dart; app.dart; all screen entry actions.

**Write/do:**

1. Draw the route table in docs/decisions.md and map every visible action to a screen or intentional validation outcome. Choose the taught Navigator approach; go_router is an alternative only if you deliberately use its course pages.
2. Test Start/auth/guest → Home → each mode → Setup → Question → Results → Review; also ranks, history, challenge details, packs and settings.
3. Review Back and replacement behavior. Avoid duplicate MaterialApp roots and duplicate theme/session ownership.
4. Check widgets for local styling literals and move theme-controlled colors/text/spacing into the theme.

**Check:** No dead-end button required by the spec; no route restarts the active draft unexpectedly; dark mode propagates to every screen.

**Save:** Create a navigation/component table. Capture a short optional navigation rehearsal for your own debugging; final two-minute recording waits for T43.

## T15 — Check both sizes, both themes and rotation

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** L3 pp.33,39–43,48–51; E2 pp.27–31; L9 pp.14–21.

**Files/places:** Existing UI and draft state; docs/test-cases.md.

**Write/do:**

1. Run every page in phone portrait and tablet/landscape, using actual emulator size/configurations. Check keyboard, SafeArea, overflow and scrolling.
2. Enter setup/profile/pack draft values, select an option, then rotate. Confirm text, selection and session placeholders remain the same.
3. Fix layout ownership issues before screenshots. T31 later repeats rotation with the real running timer and score.

**Check:** Both responsive layouts are visibly different where required; entered state is preserved; no render overflow or unreadable dark-theme text.

**Save:** Record each UI check as an actual pass/fail with device configuration. Fix failures before T16; do not label unrun checks passed.

## T16 — Capture MS1 evidence and component inventory

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** Project MS1 instructions; 09-evidence-and-reporting.md.

**Files/places:** evidence/MS1/; docs/component-inventory.md; docs/reports/MS1.docx.

**Write/do:**

1. Use the complete screen × layout × theme matrix. Take real screenshots of the working Dart layouts, not design mockups.
2. For each page list its Dart files, widgets/components, state owner and navigation actions. Keep code-file ordering clear for the Word appendix.
3. Include an example with invalid input and long text; avoid screenshots with emulator debug errors.

**Check:** Every screen group and additional page is represented; both themes and both answer layouts are evidenced, not just claimed.

**Save:** Save files with the naming convention in the evidence guide and cross-reference each in the report draft.

## T17 — Write, export and submit MS1

Status: [ ] not started / [ ] in progress / [ ] verified. Record the real state in the [tracker](12-progress-tracker.md).

**Read:** Project first milestone and Git tag requirements.

**Files/places:** docs/reports/MS1.docx, MS1.pdf; private Git history.

**Write/do:**

1. Write your own layout descriptions, paste the actual Dart source as instructed and attach real page screenshots with the component list.
2. Export Word to PDF and reopen it: check code legibility, missing images, page breaks, theme/layout coverage and filenames.
3. Commit the completed milestone and tag MS1 at the actual commit; push tag/history. Upload PDF to LMS or Teams if instructed and check submission confirmation.

**Check:** Full layout requirement is covered. Record any explicitly deferred integrations honestly; MS1 being ungraded does not make its submission optional.

**Save:** Save PDF, source Word, real Git tag/activity evidence and submission receipt. Mark T17 done only after upload confirmation.
