# Screenshots, reports, research and video schedule

Produce evidence as the feature becomes reliable. Write the submitted report and app survey yourself; these are planning prompts and checklists only. Never record a planned test as a passing result.

## Evidence naming and privacy

Within `quiz_arena/evidence/`, use paths like `MS1/home_phone_light.png`, `MS1/question_landscape_dark.png`, `MS2/queue_offline_pending.png`, `final/challenge_deviceA_result.png`. Use an accompanying inventory with screen, device/size, orientation, theme, build commit and what the image proves.

Show readable app content. Avoid passwords, tokens, admin credentials, private user information and irrelevant desktop clutter. Keep original screenshots; do not edit them to show functionality that did not run.

## Capture schedule

| When | Save | Purpose |
| --- | --- | --- |
| T02 | flutter doctor, emulator config/boot, tool versions | Reproducible setup |
| T03 | First working Android run | Start of project activity |
| T04 onward | Meaningful Git history snapshots and per-person contribution notes | Continuous real version-control activity |
| T06 | Theme toggle + restart preserving mode | R1 theme evidence |
| T07–T15 | Draft page captures as checkpoints | Catch missing content before MS1; replace outdated captures |
| T16 | Complete MS1 screenshot matrix below | Required first report |
| T17 | MS1 PDF, Word source, tag and submission receipt | Milestone delivered |
| T19–T20 | Schema/relationships/indexes, create/upgrade checks, cache offline and encryption proof | R3/MS2 |
| T21–T22 | Firebase initialized, register/login/recovery/guest, failure/uniqueness cases | Auth/MS2 |
| T24–T28 | Sanitized client config/interceptor tests, decoded response, queue before/after replay, rules rejection | API/cloud/offline/conflict evidence |
| T29 | Updated complete MS2 layouts/content + test scenarios | Required second report |
| T30 | MS2 PDF, Word source, tag and submission receipt | Milestone delivered |
| T31–T39 | Working games, review, two-device challenges, packs, charts, voice and notifications | Final functional evidence |
| T40–T42 | Actual test logs/scoreboard, unattended runner, final screenshot matrix and known bugs | Final QA evidence |
| T43 | Rehearsal, final two-minute video, unlisted URL check, final PDF | Final presentation/report |
| T44 | Final tag, APK install check, ZIP/test-package verification, all individual upload receipts | Delivery audit |

## Screenshot matrix for every page

For MS1 capture **phone portrait light, phone portrait dark, tablet/landscape light, tablet/landscape dark** for every page. Use the same matrix for changed pages in MS2/final. The spec requires phone/tablet layouts and landscape answer behavior; separately exercise phone landscape even if tablet already shows 2×2.

| Page/group | Include beyond its default state |
| --- | --- |
| Splash | Loading animation visible in a frame; short internal clip if needed |
| Login/register/recovery | Validation errors, guest action and recovery confirmation once functional |
| Home | Four modes, daily state, streak and entry points |
| Game Setup | Category/difficulty/count, pass-and-play 2–4 names, duplicate-name/count error |
| Question | Four options, timer, score and lifelines; portrait column and landscape/tablet 2×2 |
| Results | Score/correct count/time and mode participant outcome |
| Review | Correct/wrong/skipped/timed-out answer rows with correct answer and time |
| Leaderboards | Global and weekly views with ranks and test identities |
| Profile | Nickname and live metrics, settings route |
| Accuracy | Actual labeled chart, empty-data state |
| History | Multiple saved matches and link to immutable review |
| Challenges | Sent/received and challenge detail/result states |
| Settings | Theme/voice/notification choices; restart persistence proof |
| Packs | Browse/list, editor four options/one correct, validation and shared pack |

Screenshots alone cannot prove rotation preserves time, background encryption, retry idempotency or two-device delivery. Use real logs/tests and short clips alongside them. Keep the report readable with figure labels and references; do not omit screenshots of pages just because they share a screen group name.

## MS1 Word/PDF checklist — T16–T17

Write a student-authored layout document containing:

- Project/group/member identifiers and version/date.
- Full UI/navigation inventory and layouts for every page, in both themes/sizes.
- Actual Dart layout code copied into Word, organized by filename as the instruction requires.
- Screenshot figures with captions explaining which layout/theme they show.
- For each layout: components/widgets, state owner and navigation destination.
- Theme palette/type/spacing choices and how they are retrieved from the theme.
- Rotation/entered-data checks and actual known layout issues.

Export as PDF, reopen and inspect all pages, submit as instructed, and retain the receipt. No MS1 final-demo video is required by the supplied milestone instructions; internal clips are optional debugging evidence.

## MS2 Word/PDF checklist — T29–T30

Update the layout/navigation document and include:

- All pages navigable with content; distinguish real integration from remaining fixtures.
- Actual Dart code, identified by file.
- Configured dev/prod Dio, four interceptors, token/encoding/error/retry responsibilities.
- Firebase sign-in/profile behavior and data/rule structure.
- SQLite table relationships/indexes/migrations/encryption design and evidence.
- Own pending queue, offline cache and conflict strategy with actual scenarios.
- Screenshots of functioning pages and integration evidence.
- Test-case scenarios with expected results; clearly label actual runs versus planned tests.

Export/reopen/check, tag MS2, submit the PDF and save the receipt. An incomplete required interceptor/encryption feature must remain visible in status, not become “done” through report wording.

## Research work from T01 through T43

Maintain your own `docs/research-log.md` while developing, rather than searching for 15 references the night before delivery. A reference record needs author/organization, title, publication/version date if available, URL/identifier, access date, the specific claim you use and your own notes. Check each source yourself; no fabricated citations or AI-written survey text.

Research topics to cover for this option:

1. Similar trivia/game apps: actually inspect them, compare comparable features, describe advantages/disadvantages and record your method/version/date.
2. Client/server architecture in mobile games and request/response timing.
3. REST/HTTP method/URL/query/header/body/status behavior actually used by OpenTDB.
4. Encodings, sessions, request-rate control, retries and duplicate avoidance.
5. Leaderboard data modeling, weekly best/aggregation, client trust and synchronization conflicts.
6. Offline-first design, caching and eventual replay of locally queued changes.

Use at least **15 relevant cited references** in the final literature review; cite claims near where you use them. The API/service docs can support implementation details but do not replace a substantive literature review. Keep factual observations separate from your own evaluation and from the course's example claims.

## Final report section checklist — T43

| Required section | What you must write/attach yourself |
| --- | --- |
| Introduction | Purpose, audience, game modes, objectives, team/version |
| Functionality and user guide | How to register/guest/play/review/challenge/share/settings, offline behavior |
| Survey/comparative analysis | Your observations of similar apps with advantages/disadvantages; cite sources/screenshots appropriately |
| Literature review | Option topic, 15+ verified references and your synthesis |
| REST/HTTP analysis | Actual API operation/request/response/token/encoding/rate/retry observations |
| UI design | Detailed page descriptions, screenshots, components, themes, responsive/rotation behavior |
| Code description/navigation | Actual file/layer responsibilities, state ownership, route scenarios, schema/relationships, queue/conflict strategy, encryption |
| Test plan and scoreboard | Named cases, setup/mocks/device environment, expected/actual outcomes, logs and unattended script instructions |
| Known bugs | Reproduction steps, impact, status and limits; do not claim nonexistent completeness |
| Git activity | Private repo link, instructor access, real activity screenshot, tags MS1/MS2/Final Delivery |
| Work statement | Per-member actual contribution matching files/tests/commits and demo responsibilities |
| Video link | Working unlisted two-minute demo URL |

Add a contents page, figure/table labels and a references section if useful. Use the instructor's required template if one is supplied later. No report length/deadline was provided; do not invent one.

## When to record the video

**Record the final video at T43, after T42 regression and final screenshots.** Before this, record short private feature clips only if they help demonstrate/debug a behavior; they are not the submitted final video.

Proposed 120-second rehearsal storyboard (adapt to show real completed work):

| Time | Show |
| --- | --- |
| 0–10 s | App identity, login/guest entry and Home |
| 10–25 s | Setup/category/difficulty, theme change, responsive answers/rotation |
| 25–50 s | Timed questions, a voice answer/TTS example, 50/50/skip, Results and Review |
| 50–70 s | Offline cached play, durable pending score, reconnect/history/rank update |
| 70–90 s | Two-device challenge using same question set and related notification/result |
| 90–105 s | Pack editor/share plus profile/history/accuracy |
| 105–120 s | Automated test summary, key final status and concise close |

Use fast but legible transitions; do not splice a failure into a fake success. The full report/test evidence covers requirements too detailed for two minutes. Notifications requiring wait/time changes can be demonstrated with an honestly identified test setup. Agree narration/ownership with the team; all members must still attend and present their own work at the separate instructor demo.

Upload unlisted on YouTube using your account, verify the link without relying on account login, and place that exact link in the final PDF. Retain the original recording. No upload is performed by this planning task.
