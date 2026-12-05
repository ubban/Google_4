# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static web project containing **Sky Fighter**, a Raiden-style
vertical shoot-'em-up that runs in the browser on an HTML5 `<canvas>`.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup (~lines 1–361), CSS (`<style>`, ~lines 10–359), and JavaScript (`<script>`, ~lines 422–1667). |
| `README.md` | Minimal project readme. |

There is no `package.json`, bundler, framework, test suite, linter, or CI config.
Do not invent build or test commands. To run the game, open `index.html` in a browser
(or serve the directory with any static server).

## Architecture of `index.html`

The file is one self-contained document. Keep it that way unless the user asks for a split.

- **Markup**: a `#container` holds the `<canvas id="gameCanvas">`, a pill-style HUD
  (`#hud`: score, best, multiplier, weapon, hearts, bombs), boss bar, stage banner,
  combo popup, top-bar buttons (`#muteBtn`, `#motionBtn`, `#pauseBtn`), touch controls
  (`#touchControls`), and the start/game-over `#overlay`.
- **Script**: wrapped in a single IIFE `(function () { ... })();`. Nothing is exposed on
  `window`, so helpers stay private. Keep new code inside the IIFE.
- **Sections** inside the script are marked with `// ---------- Name ----------` comments.
  Follow that convention when adding a section.
- **Game loop**: `update(dt)` advances state, `draw()` renders, and `loop(now)` drives both
  via `requestAnimationFrame`. Pause is handled by `togglePause()`.
- **Tuning data** lives in top-level `const` tables near the top of the script:
  - `DIFFICULTIES` (spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier)
  - `KILLS_PER_STAGE`
  - `THEMES` (per-stage sky, cloud, and sun palettes)
  - `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`)
  - `BOSSES` (names, colours, HP multipliers)
  - `BOSS_PATTERNS` (bullet pattern functions such as `fireRadial`, `fireCross`, `fireHomingSeeded`)
- **Persistence** uses `localStorage` with the keys `skyfighter.bestScore`,
  `skyfighter.muted`, `skyfighter.difficulty`, and `skyfighter.reducedMotion`.
  Reads and writes can fail in private or restricted browsing, so keep them tolerant of
  missing values. Do not rename these keys without a migration, because it would reset players' saved data.
- **Audio** is synthesized with the Web Audio API (`ensureAudio`, `beep`, `noiseBurst`, and the `sfx` object).
  Audio starts only after a user gesture.
- **Adaptive quality**: `trackPerf()` lowers the `quality` level when frame time is high.
- **Input**: keyboard (arrows/WASD, Space fire, X or Shift bomb, P or Esc pause), mouse
  (move to steer, click to fire), and touch (joystick on the left, FIRE and BOMB buttons).
  Input handling lives around `keydown`/`keyup`, the joystick helpers, and `canvasPointFromEvent`.
- **Layout**: the canvas uses a fixed logical size (`BASE_W = 480`, `BASE_H = 720`) and is
  scaled by `resize()`. Gameplay coordinates should stay in these logical units.
- **Accessibility**: `announce()` writes to the `#srLive` live region. Reduced-motion mode
  (`body.reduced-motion`) disables screen shake, flashes, and pulses. Respect both when adding effects.

## Working conventions

- **Edit in place, keep it self-contained.** Do not add npm dependencies, a build step, or
  external scripts unless the user asks. The game is meant to open directly from the file.
- **Preserve the visual language.** Use the existing HUD pill style, glassmorphic overlay card,
  and palette tokens. Follow the existing `draw*` helper style for new sprites.
- **Keep gameplay tuning in the data tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`)
  instead of hard-coding numbers in update or draw logic.
- **Mobile matters.** The layout uses `touch-action: none` and safe-area insets. Check any
  UI change at phone width with no horizontal scroll.
- **Verify by running it.** There are no automated tests, so exercise changes in a browser:
  start a game, check each difficulty, a stage transition, a boss fight, pause and resume,
  game over, and that the best score persists after reload. Report plainly when you could not do this.
- **Commits**: keep changes focused. Write messages in the imperative mood and describe the gameplay or
  UI effect, as the existing commit history does.

## Things to be careful about

- Do not break the single-IIFE structure. Stray globals or duplicate `const` names inside the
  script will fail silently or throw at load time.
- When changing the `update`/`draw` order or the boss pattern functions, check that bullets and
  collision (`rectsOverlap`) still behave the same for both player and enemy shots.
- The `index.html` file is about 1,670 lines. Read the section you are changing instead of
  assuming line numbers, because they move as the file changes.
