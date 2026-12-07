# Quiz Arena project plan

This is your working checklist for **Major Task Option 2: Quiz Arena**, CSE431/CSE442, Fall 2026, specification V1.0 supplied in chat. You implement the app; the assistant explains the reading and reviews each small step. These files are planning notes, not text to paste into the submitted report.

**Start with Task T01 in [the MS1 guide](04-MS1-layout-guide.md).** Do not create every planned file at once. Complete one task, run/check it, save its evidence, record your progress, then commit your own work. No Flutter project, Firebase project, database, repository, or submission has been created by writing this plan.

## Read in this order

| File | Use |
| --- | --- |
| [01 Requirements](01-requirements.md) | Complete checklist of required behavior, marks and submission rules. |
| [02 Ordered roadmap](02-ordered-roadmap.md) | Dependency order and milestone gates. |
| [03 File structure](03-file-structure.md) | Where each screen, model, ViewModel, repository and data source will go. |
| [04 MS1 layout guide](04-MS1-layout-guide.md) | T01–T17: setup, themes, responsive screen components, navigation and MS1 PDF. |
| [05 MS2 services guide](05-MS2-services-guide.md) | T18–T30: models, SQLite, Firebase, Provider, Dio, queue and MS2 PDF. |
| [06 Final features guide](06-final-features-guide.md) | T31–T44: gameplay, modes, sharing, rankings, voice, notifications and QA. |
| [07 Database and sync design](07-database-and-sync.md) | All eight required tables, migrations, indexes, conflict strategy and encryption gap. |
| [08 Tests](08-test-plan.md) | Test cases, offline mocks, regression script contract and results scoreboard. |
| [09 Evidence and reporting](09-evidence-and-reporting.md) | Exactly when to take screenshots, what to write, and when to record the video. |
| [10 Run and submit](10-run-and-submit.md) | Working-directory commands, run modes, two devices, APK and individual submission. |
| [11 Course gaps and decisions](11-course-gaps-and-decisions.md) | Missing teaching material, uncertain requirements and decisions to confirm before coding affected features. |
| [12 Progress tracker](12-progress-tracker.md) | Resumable task status, evidence paths, commits, issues and team ownership. |
| [13 Requirement coverage](13-requirement-coverage.md) | Audit each requirement against tasks, tests and delivery evidence. |

## How to work with the assistant

Say “guide me through T01” or give the task ID and your current code/error. For that task the assistant will give the smallest reading, explain the course technique, describe what you should write, and help you check the result. You write the Dart and your report in your own words.

Each guide card has **Read → Write/do → Check → Save**. Readings refer to physical PDF pages, including covers. Abbreviations link below to the full source filenames; the linked extracted files contain original PDF page links.

## Reading key

| ID | Exact source |
| --- | --- |
| L1 | [Lec1-Module_1_Intro_to_Mobile_Programming.pdf](../knowledge-base/sources/L1.md) |
| L2 | [Lec2-Module_2_Dart_Fundamentals.pdf](../knowledge-base/sources/L2.md) |
| L3 | [Lec3-Module_3_Flutter_UI_Lifecycle_Navigation.pdf](../knowledge-base/sources/L3.md) |
| L4 | [Lec4-Module_4_Lists_Forms_APIs_WebView (2).pdf](../knowledge-base/sources/L4.md) |
| L5 | [Lec5-Module_5_Data_Persistence_Design_Patterns (1).pdf](../knowledge-base/sources/L5.md) |
| L6 | [Lec6-Module_6_Firebase.pdf](../knowledge-base/sources/L6.md) |
| L8 | [Lec8-Animation_TTS_STT.pdf](../knowledge-base/sources/L8.md) |
| L9 | [Lec9-State_Management.pdf](../knowledge-base/sources/L9.md) |
| LC | [5-appLifecycle (1).pdf](../knowledge-base/sources/LC.md) |
| S1–S6 | [Lab sheets source index](../knowledge-base/PAGE_INDEX.md) — files under labs/ |
| E2 | [Lab 2.pdf](../knowledge-base/sources/E2.md) — under labs-explain/ |
| E3 | [Lab 3.pdf](../knowledge-base/sources/E3.md) — under labs-explain/ |
| E4 | [Lab 4.pdf](../knowledge-base/sources/E4.md) — under labs-explain/ |
| E5 | [Lab5_Slides.pdf](../knowledge-base/sources/E5.md) — under labs-explain/ |
| E7 | [Lab7_Slides.pdf](../knowledge-base/sources/E7.md) — under labs-explain/ |

## Evidence and task state

Use the proposed `evidence/`, `docs/`, and `test-results/` folders from the file-structure guide when you reach the related task. Real screenshots, real run logs and real commits are required. A checkbox stays unchecked until you have verified the behavior; a planned feature is not a working feature.

Implementation details derived from the specification (table fields, component names and task decomposition) are **project design proposals**, not claims that those exact designs appear in the slides. Where implementation needs a technique absent from the slides, the task points to a gap ID. Under your latest instruction, the assistant may use a necessary extension after explaining it as “Beyond the slides”. Keep it minimal and verify its technical details when implementing. Requirement ambiguities still need clarification.

Deadlines, group number, team names, repository URL and instructor contact have not been supplied. Record them in the tracker. No dates or team allocations have been invented.
