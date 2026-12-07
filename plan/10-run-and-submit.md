# Run, test, build and submission checklist

These are planned commands/instructions for when you create the app. Nothing here has been executed against a Flutter project yet. The shell examples use Linux bash, matching this workspace. Tool/API behavior must be checked against the actual installed environment during implementation. The Flutter setup/run commands follow L3 pp.12–17 and S1 pp.2–6; the automated test/adb packaging steps are **Beyond the slides — G06**.

## 1 Check tools — T02

Run from a terminal:

```bash
flutter doctor
flutter --version
flutter devices
adb devices
```

Resolve Android SDK/toolchain issues using S1. Boot the emulator from Android Studio's Device Manager; do not confuse a browser/desktop target with the required Android target. Save the real emulator IDs. Android device IDs differ between machines/runs.

## 2 Create the project once — T03

From the workspace `/home/seif/Uni/mobile`, first check that the app folder does not already exist. Only when T03 begins:

```bash
flutter create quiz_arena
cd quiz_arena
flutter pub get
flutter run
```

When multiple targets are connected, use `flutter devices` and pass the actual ID to `-d`. Subsequent commands run from `/home/seif/Uni/mobile/quiz_arena`. Do not repeatedly recreate the project or overwrite your existing code to fix an error.

During `flutter run`, use `r` for hot reload and `R` for hot restart as taught in S1 p.6. Changes to native plugin/platform configuration often need a stop and fresh run. A restart is not a substitute for correctly preserving state on rotation.

## 3 Add dependencies only at the relevant step

Use the course `flutter pub add package_name` pattern when the relevant task starts. The proposed dependency families are listed in the file-structure guide. Do not paste an invented bulk package/version list. Commit the actual pubspec and lockfile policy the team uses, and document any required native configuration.

## 4 Run development and production configurations — T24 onward

Proposed environment selector: `APP_ENV`, implemented by you in `lib/config/environment.dart`. Once implemented, examples are:

```bash
flutter run --dart-define=APP_ENV=dev
flutter run --dart-define=APP_ENV=prod
```

These commands will not configure anything by themselves until your environment reader exists. Define the required API base URL, timeouts and default headers centrally for each environment; expose additional --dart-define keys if that is your chosen configuration approach. Document the exact keys and nonsecret values in your app README. Invalid environment settings should fail clearly. Default headers/session-token handling must follow actual API documentation; no real endpoint/rate limit is invented in this plan.

Use dev mode for development logging and sanitized protocol evidence. Prove logging is disabled for prod. Do not put secrets into command history/logs or assume --dart-define makes a value secret inside an APK.

## 5 Firebase setup — T21

Follow L6 pp.17–23 and E5 pp.8–18: team account/project, enabled Email/Password, Cloud Firestore, CLI configuration, generated options and initialization before runApp. The Android application identifier must match the registered app. Use your actual project ID, not the lecture demo's ID.

No Cloud Functions, paid Blaze or paid service is permitted. A Firebase user account, a project console account and an app player profile are different things. Keep ownership and instructor-access arrangements in the tracker.

## 6 Two-device challenge run — T34

Boot two emulator instances, or emulator + phone, then list actual targets:

```bash
flutter devices
adb devices
```

Open a separate terminal for each app run. In each terminal set the actual chosen ID (replace the illustrative value):

```bash
quiz_device_id='ACTUAL_DEVICE_ID'
flutter run -d "$quiz_device_id" --dart-define=APP_ENV=dev
```

Sign in with different test accounts. A sends challenge to B; verify exact questions on both sides, accepted first completion, results, rankings and event notification behavior. Record each device ID/account alias in test evidence. Do not show passwords in video/screenshots. Manual two-device proof does not replace the required automated integration coverage.

## 7 Routine checks and tests — once implemented

From the Flutter root, use checks appropriate to the installed toolchain and configured tests:

```bash
dart format --output=none --set-exit-if-changed lib test integration_test
flutter analyze
flutter test test
```

The formatting command assumes `test/` and `integration_test/` exist; run against the actual existing directories. Fix formatting intentionally rather than blindly altering unrelated code.

An ordinary Flutter integration invocation, once the test setup supports it, is:

```bash
flutter test integration_test -d "$quiz_device_id"
```

Your Firebase/mock/backend flags and any special integration runner setup must also be passed according to the implemented environment. This is a starting command shape, not a finished all-cases test package. Never count a live API-dependent test suite as satisfying the offline mock requirement.

## 8 Required one-command test package — T41

After you write/prove it, the proposed Linux entry is:

```bash
bash scripts/run_all_tests.sh
```

The script must use adb, run all required suites/device cases, create logs and return failure status without human interaction. See the full contract in [08-test-plan.md](08-test-plan.md). If the team chooses PowerShell instead, document the actual `.ps1` entry and its invocation from Windows command prompt. You only need the supported shell option you choose; do not claim both implementations exist without testing both.

The README must specify tools/versions, Android SDK/adb access, emulator configuration, permissions/accounts/test data provisioning, environment flags, device selection, exact command, log locations and failure diagnosis. A screenshot of a passing `flutter test` command alone is not the required adb installation/test package.

## 9 Build and verify the deliverable APK — T42/T44

After final testing/configuration, build the Android artifact required by the instructor. Proposed final build command:

```bash
flutter build apk --release --dart-define=APP_ENV=prod
```

Verify the actual build output and configuration; standard output is commonly `build/app/outputs/flutter-apk/app-release.apk`. If the project uses a different build layout, record the real path. Test the exact final APK on the Android emulator, including fresh install, authentication, offline behavior and native permissions. A debug-only working run does not establish that the submitted release APK works.

Copy/rename the final APK for each student using the supplied pattern `grp_num_std_name.apk`, replacing placeholders with actual group/student details. Do not overwrite the source artifact with an unrelated older build. Keep a build/commit record and optionally a checksum to distinguish final packages.

## 10 Package inventories

**Project ZIP**: include the Flutter project source, required assets, pubspec/lock/configuration as appropriate, platform setup, tests, scripts, Firebase rule/index definitions, actual README and documentation needed to reproduce the app. Exclude credentials/service-account keys, machine caches, build outputs duplicated unnecessarily and `.git` internals unless specifically requested. Course PDFs and this planning workspace do not belong in the app ZIP by default. The online private Git repo retains real history.

**Test package**: include the chosen Bash/PowerShell script, complete test environment/configuration/fixtures, unit/widget/integration tests and any helper files/build artifacts the runner explicitly needs, with README and actual example logs. If it expects the project source, package that dependency or explain the exact placement; avoid an entry point that only works in your personal machine's absolute path.

**Report PDF**: final student-authored report with all required sections, actual test scoreboard, repo/access/tags, work statement, screenshots and working unlisted video link. Keep the editable Word source locally too.

## 11 MS1 and MS2 delivery sequence

- [ ] Finish the milestone gate and evidence.
- [ ] Copy actual Dart code into Word as instructed, identify files and list components/scenarios for that stage.
- [ ] Export/reopen PDF and verify readability/screenshots.
- [ ] Commit/tag/push the source version: MS1 then MS2.
- [ ] Submit PDF to LMS or Teams if instructed.
- [ ] Reopen/verify uploaded file and save receipt/date.

Neither milestone is graded, but both incremental reports are requested. The final video is not an MS1/MS2 requirement in the supplied instructions.

## 12 Final delivery per student

- [ ] Actual final tag pushed (record agreed spelling for “Final Delivery”; proposal FINAL_DELIVERY).
- [ ] Private repo link works and instructor viewing access verified.
- [ ] Final report PDF opens and contains all sections and video URL.
- [ ] Project ZIP extracts into a clean folder and can be built from its README.
- [ ] Final renamed APK installs/runs on required Android emulator.
- [ ] Test package runs unattended and creates logs; failed tests give nonzero status.
- [ ] Two-minute YouTube video is unlisted and viewable by link.
- [ ] Each student uploads PDF, project ZIP, own APK and test package individually.
- [ ] Verify each uploaded artifact, filenames and receipts before actual deadline.
- [ ] All group members attend the scheduled demo together; each presents their own contribution.

Do not upload to LMS/YouTube, invite users or deploy rules as a side effect of reading this plan. Those actions occur when you reach the task and explicitly carry out the delivery/account action.
