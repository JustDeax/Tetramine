<!--suppress ALL -->
![license](https://badgen.net/static/license/Apache%202/gray)
![release](https://img.shields.io/github/v/release/JustDeax/Tetramine.svg)
![minSdk](https://badgen.net/static/minSdk/24/yellow)

<div align="center">
  <img src="app/src/main/ic_launcher-playstore.png" alt="Tetramine" width="128" height="128" />
  <h1>Tetramine</h1>
  <h3>Modern minimalist tetris for Android</h3>
  <a href="https://github.com/JustDeax/Tetramine/releases/latest">
    <img alt="Get it on GitHub" src="https://i.ibb.co.com/16WW8Rm/get-it-on-github.png" width="200" />
  </a>
</div>

<p align="center">
  <img src="./metadata/en-US/images/phoneScreenshots/1.png" alt="Main menu" height="300" />
  <img src="./metadata/en-US/images/phoneScreenshots/2.png" alt="Gameplay" height="300" />
  <img src="./metadata/en-US/images/phoneScreenshots/3.png" alt="Modes" height="300" />
  <img src="./metadata/en-US/images/phoneScreenshots/4.png" alt="Statistics" height="300" />
  <img src="./metadata/en-US/images/phoneScreenshots/5.png" alt="Settings" height="300" />
</p>

Classic falling-block puzzle game with touch controls and a minimalist Material 3 UI. Fully open source, with the entire history available in git.

## Features

- [x] Classic mode (levels 0–20) and Practice mode with fixed speed
- [x] 7-bag piece randomizer, ghost piece, soft drop, and hard drop
- [x] Wall-kick rotation, T-Spin, Back-to-Back, Combo, and Perfect Clear scoring
- [x] Configurable gesture controls (sensitivity, hard-drop trigger, optional 2-direction rotation) and interactive first-launch guide
- [x] Light, Dark, AMOLED, and Material You dynamic themes; adjustable grid spacing, corner radius, and cell opacity
- [x] Level-based soundtrack with smooth track transitions
- [x] Automatic mid-game save/restore and Total / Best statistics
- [x] Localized in English, German, Spanish, French, and Russian

<details>
<summary>Game mechanics (wall-kicks, scoring, notifications)</summary>

**Wall-kick rotation:** when a piece cannot rotate in place, the engine checks offset shifts (mirrored for counter-clockwise rotation) to find a valid position:

```kotlin
val kickOffsets = listOf(
    0 to 0,   0 to -1,  0 to 1,
    0 to -2,  0 to 2,  -1 to 0,
   -1 to -1, -1 to 1,   1 to 0
)
```

**Scoring** (line clears scale by `level + 1`):

| Action | Points |
| :--- | :--- |
| Soft / Hard drop | +1 / +2 per cell |
| Single / Double / Triple | 100 / 300 / 500 |
| Tetramine (4 lines) | 800 |
| T-Spin Single / Double | 800 / 1200 |
| Combo | +50 × combo |
| Back-to-Back (4 lines / T-Spin) | +50% base points |
| Perfect Clear | +1800 |

**Action notifications:** top popups highlight Back-to-Back, Tetramine (4 lines), T-Spin Double, Perfect Clear, and Combos (x3, x5, x7). Disabled above level 10 to stay out of the way.

</details>

---

## Tech Stack

- **Kotlin**, Android SDK (`minSdk 24`, `targetSdk 37`), Gradle Kotlin DSL + Version Catalog
- **MVVM** (`AndroidViewModel`), **Coroutines**, **StateFlow** (`repeatOnLifecycle`)
- **Custom Canvas Views**, **Material 3** (Dynamic Colors, AMOLED), **ViewBinding**, **Jetpack Navigation**
- **Media3 ExoPlayer** for audio playback and crossfading
- **Gson** & **SharedPreferences** (Kotlin property delegates)
- **JUnit 4**, R8 shrinking, reproducible release builds

## Code Overview

- **Game engine** ([Tetramine.kt](app/src/main/java/com/justdeax/tetramine/game/Tetramine.kt), [Tetromino.kt](app/src/main/java/com/justdeax/tetramine/game/Tetromino.kt)): pure Kotlin, no Android imports. Handles the 20×10 board, 7-bag queue, matrix rotation with wall-kicks, ghost piece calculation, 3-corner T-Spin detection, and scoring.
- **Custom rendering & gestures** ([BaseBoardView.kt](app/src/main/java/com/justdeax/tetramine/view/BaseBoardView.kt), [BoardView.kt](app/src/main/java/com/justdeax/tetramine/view/BoardView.kt), [PreviewView.kt](app/src/main/java/com/justdeax/tetramine/view/PreviewView.kt)): renders cells directly on `Canvas` while reusing `Paint` and `RectF` inside `onDraw`. `BoardView` maps touch events to `GameController` actions with configurable thresholds and piece-relative 2-direction tap rotation.
- **Game loop** ([TetramineGameViewModel.kt](app/src/main/java/com/justdeax/tetramine/game/TetramineGameViewModel.kt), [GameActivity.kt](app/src/main/java/com/justdeax/tetramine/activity/GameActivity.kt)): coroutine timer on `Dispatchers.Default` across 21 speed levels (`800ms` down to `120ms`); UI collects `board` and `level` `StateFlow`s via `repeatOnLifecycle`.
- **Audio** ([MusicManager.kt](app/src/main/java/com/justdeax/tetramine/game/MusicManager.kt)): switches between 3 tracks by level (`0–9`, `10–19`, `20`) using two `ExoPlayer` instances for coroutine-driven volume crossfades on loops and level transitions.
- **Persistence** ([PreferenceManager.kt](app/src/main/java/com/justdeax/tetramine/PreferenceManager.kt), [GameSnapshot.kt](app/src/main/java/com/justdeax/tetramine/util/GameSnapshot.kt)): `SharedPreferences` accessed via `ReadWriteProperty` delegates; full mid-game state is serialized to JSON with Gson on pause/exit.
- **Platform details**: edge-to-edge insets, Predictive Back (API 33+ with fallback in [onBackListener.kt](app/src/main/java/com/justdeax/tetramine/util/onBackListener.kt)), per-app locale config, and reproducible APK packaging in [app/build.gradle.kts](app/build.gradle.kts).

```text
com.justdeax.tetramine
├── activity/          BaseActivity, MainActivity, GameActivity
├── fragment/          MainMenu, ChooseMode, Statistics, Settings, AboutGame
├── game/              Tetramine, Tetromino, TetramineGameViewModel, MusicManager
├── view/              BaseBoardView, BoardView, PreviewView
├── window/            AchievementPopup, GuidePopup, dialogs
├── util/              GameSnapshot, constants, insets, back listener, formatting
└── PreferenceManager  SharedPreferences delegates
```

## Build

Requires JDK 11+ and Android SDK (`compileSdk 37`).

```bash
./gradlew assembleDebug
./gradlew testDebugUnitTest
```

## License

Licensed under the [Apache License 2.0](LICENSE).
