# Quiz Arena — course workspace

CSE431 & CSE442 Mobile Programming, Fall 2026.

This repository combines the course material, learning notes, project plan and Quiz Arena Flutter application for the team.

| Folder | Contents |
| --- | --- |
| `lecs/` | Lecture PDFs |
| `labs/` | Lab PDFs |
| `labs-explain/` | Lab explanation PDFs |
| `knowledge-base/` | Course techniques, PDF page index and extracted source passages; start with `knowledge-base/README.md` |
| `plan/` | Ordered implementation steps, progress tracker, evidence and submission checklists; start with `plan/README.md` |
| `quiz_arena/` | Flutter application, tests, MS1 screenshots and Word/PDF report |

## Run the application

Install Flutter and configure Android, then connect a phone or start an emulator:

```bash
cd quiz_arena
flutter pub get
flutter devices
flutter run -d <device-id>
```

See `quiz_arena/README.md` for the current application scope and validation commands.

The separate application repository is https://github.com/seif-estavo/quiz_arena. This workspace includes its files at commit `b1f3c93`; the two repositories do not synchronize automatically. Build outputs, local tooling and nested Git metadata are excluded.
