# Mind Maths

A fast, offline mental-arithmetic trainer for Android. Kotlin, Jetpack Compose and Material 3,
with a single accent colour, no accounts, no network and no permissions.

The app is built around one idea: you never press **Submit**. Type the answer, and the moment the
digits can only mean one thing the app scores it, shows the result for half a second and moves on.

---

## Getting started

Requirements: Android Studio Jellyfish (2023.3.1) or newer, JDK 17, Android SDK 34.

```bash
# from the project root
./gradlew :app:assembleDebug          # build the debug APK
./gradlew :app:testDebugUnitTest      # 85 JVM tests (unit, database, migration, UI flows)
./gradlew :app:lintDebug              # static analysis, 0 errors
```

Open the folder in Android Studio and press Run. There are no extra steps: no API keys, no
environment variables, no local configuration to write. The Gradle wrapper downloads the pinned
Gradle 8.7 distribution on first use.

| Setting | Value |
| --- | --- |
| Application id | `com.mindmaths.app` |
| minSdk / targetSdk / compileSdk | 24 / 34 / 34 |
| Kotlin | 2.0.0 (Compose compiler plugin) |
| AGP / Gradle | 8.4.2 / 8.7 |
| Java | 17, with core-library desugaring for java.time on API 24 |

Screenshots of the real app (captured by the Robolectric flow test on a 411×891 dp phone) are in
`docs/screenshots`.

---

## What is in the app

**Home** — branding, a single Start Practice card, Quick Practice (60-second burst), the Daily
Challenge, a compact progress summary with links to Weekly/All-Time statistics and Mistake
Review, and the seven modules. Bottom navigation switches between Practice, Stats, Review and
Settings.

**Seven modules**, each with five difficulties (Very Easy → Expert) and the ranges shown on the
setup screen:

| Module | Questions look like | Notes |
| --- | --- | --- |
| Addition | `251 + 30` | five ranges, from within 10 up to 5-digit numbers |
| Subtraction | `640 − 218` | never negative below Expert level |
| Multiplication | `24 × 7` | difficulty widens both factors |
| Division | `96 ÷ 8` | always exact, never divides by zero |
| Tables | `7 × 8` | tables 1–50, Learning or Quiz mode, per-table tracking |
| Square Root | `√ 625` | perfect squares only, always an integer answer |
| Powers | `2⁵` | squares, cubes or general; no `0⁰`, overflow-safe |

**Tables** deserves a note: pick any set of tables (single, several, all 50, or the 1-5 / 1-10 /
1-20 / 1-35 / 1-50 presets), then start in **Learning** mode (sequential, shows the worked answer)
or **Quiz** mode (shuffled, no hints). Each table keeps its own accuracy in All-time statistics.

**Mixed Practice** offers all 15 non-empty combinations of addition, subtraction, multiplication
and division. Questions are drawn in balanced rounds so no operation dominates, and the same
question is never repeated back-to-back.

**Practice screen** — large question, an in-app numeric keypad (`1 2 3 / 4 5 6 / 7 8 9 / − 0 ⌫`
with Clear), and an answer line that fills in as you type. No system keyboard is ever shown.
Score, progress and accuracy update immediately; mistakes are saved to Mistake Review as they
happen.

**Session settings** — question count 10 / 20 / 50 / 100 / Unlimited, timer Off / 1 / 3 / 5 / 10
minutes (monotonic: time spent in the background counts, a clock change cannot lengthen a
session), difficulty, operations, and tables. The last used settings are remembered.

**Results** — accuracy ring, correct/incorrect/attempted, final score, total time, average per
question, personal best (with a badge when you beat it), and the number of mistakes saved. Then:
Practice Again, Review Mistakes, Change Difficulty, Change Operations, Home.

**Mistake Review** — every stored mistake keeps module, difficulty, question, your answer, the
correct answer, both timings and timestamps. Filter by module, difficulty or "not reviewed only";
retry a single mistake, mark it reviewed, or delete it. Nothing is ever deleted automatically.

**Daily Challenge** — one seeded set per local date, so it is identical on every attempt and on
every device. Resumable across process death, with a history of past challenges.

**Statistics** — Weekly (last 7 local days with day-by-day activity and a comparison against the
previous 7 days) and All-Time (totals, accuracy, current and longest streak, practice days,
personal bests, per-module, per-difficulty and per-table breakdowns, Mixed Practice figures,
challenge history and recent sessions).

**Settings** — theme (System / Light / Dark), haptics, local data volume and a guarded
"Clear all history". The About card states the app's position plainly: on-device only, no
internet, no permissions.

---

## Architecture

MVVM with a strict one-way data flow. `core` has no Android dependencies at all, which is why the
question generator, answer evaluator and session engine can be tested as plain JVM code.

```
app/src/main/java/com/mindmaths/app
├── core/                  pure Kotlin: modules, difficulties, question generation,
│                          answer evaluation, the session engine, number formatting
├── data/
│   ├── local/             Room: entities, DAOs, projections, database, migrations
│   ├── preferences/       DataStore: theme, haptics, last used session settings
│   └── repository/        PracticeRepository, StatsRepository, DailyChallengeRepository
├── domain/
│   ├── stats/             CivilDate, streaks, statistics models, personal bests
│   └── session/           SessionConfig codec (routes), question sources, results
├── ui/
│   ├── theme/             one palette, light and dark, typography
│   ├── components/        shared chips, cards, section labels, top bar
│   ├── navigation/        routes, NavHost, bottom bar
│   ├── home/  practice/  results/  stats/  mistakes/  tables/  challenge/  settings/
└── MindMathsApplication.kt  AppContainer (hand-rolled, six dependencies)
```

Each screen is a ViewModel (StateFlow of an immutable UI state) plus a composable that only
renders and forwards events. Room and DataStore work happens on `Dispatchers.IO`; the UI never
blocks.

### The auto-answer rule

This is the heart of the app and the part worth reading in detail
(`core/AnswerEvaluator.kt`, `core/PracticeEngine.kt`):

* An answer is only scored when it can no longer become a different correct answer. Typing `12`
  against a correct answer of `120` stays **pending**, because `120` is still reachable; the
  session never accepts the prefix.
* A **wrong** answer is scored after a short settle window (≈520 ms) once it is definitely off
  track, so a slip can still be corrected with ⌫.
* Leading zeros, empty input and a lone `−` are never scored.
* Each question is scored exactly once — the engine advances before the next key press can be
  processed, so duplicate submissions are impossible.
* Answers are integers. Division is always exact and square roots are always perfect squares, so
  the keypad only ever needs digits and a minus sign.

### Data

Room database `mind_maths.db` at schema version 2 (an exported schema and a migration test live
in `app/schemas`), tables for sessions, answers, daily challenges and settings-independent
aggregates. Every answer row stores the module, difficulty, question text, given answer, correct
answer, timings and local date, which is what makes Mistake Review and the statistics screens
cheap to compute. Statistics are derived by SQL aggregates, never by loading history into memory.

---

## Tests

`./gradlew :app:testDebugUnitTest` runs 85 JVM tests, all passing:

| Suite | Covers |
| --- | --- |
| `QuestionGeneratorTest` | every module and difficulty, ranges, exact division, perfect squares, no `0⁰`, overflow safety, seeded determinism, no immediate repeats |
| `AnswerEvaluatorTest` | multi-digit completion (`12` never accepts `120`), leading zeros, settle window, negative answers, empty input, duplicate prevention |
| `PracticeEngineTest` | scoring once, auto-advance, question limits, unlimited sessions, monotonic timer, timed expiry |
| `PracticeViewModelTest` | full session lifecycle through the ViewModel with an injected dispatcher and in-memory Room |
| `DatabaseTest` | persistence of sessions, answers, mistakes, statistics, per-table tracking, personal bests, stale-session cleanup |
| `MigrationTest` | v1 → v2 migration against the exported schema |
| `SessionConfigTest` | route codec round-trips, defensive parsing, timer and count flags |
| `StatsLogicTest` | civil dates, streaks, week comparisons, personal-best rules, formatting |
| `ViewModelAndPrefsTest` | theme and settings round-trips, settings data volume and clearing, mistake filters, weekly/all-time aggregates |
| `tools/` | Robolectric UI tests that play a full 20-question session, walk every screen and capture the screenshots in `docs/screenshots` (light and dark) |

`app/src/androidTest` holds device tests for the home screen, the setup → practice transition and
the keypad (including the assertion that no Submit or Next control exists). Compile them with
`./gradlew :app:compileDebugAndroidTestKotlin`; run them on an emulator with
`./gradlew :app:connectedDebugAndroidTest`.

---

## Offline, private, quiet

No INTERNET permission and no network code. No analytics, no ads, no accounts, no trackers, no
crash reporting. Everything is stored in the app's private storage; Android's backup rules keep
the database on device. The only permission-free behaviours used are haptics and the system
theme. Uninstalling the app removes everything it ever stored.
