# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a single self-contained HTML5 canvas page.

| File        | Purpose                                                                 |
|-------------|-------------------------------------------------------------------------|
| `index.html` | The entire game: markup (~lines 1–420), inline CSS (style block), and one inline IIFE `<script>` (~line 422 onward) containing all game logic. |
| `README.md` | Currently a placeholder (title only). Update it if setup or usage docs are added. |

There is no build step, no package manager, no bundler, no test suite, and no linter configuration. Do not introduce any of these without the user asking.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests. Verify changes by loading the page and playing: start a run, check HUD updates, pause/resume, bombs, boss fight, game over, and the best-score persistence.
- Check that the page still works at phone width and with touch controls, since the layout and controls are responsive.

## Code structure (inside `index.html`)

Everything runs inside one `(function () { 'use strict'; ... })();` IIFE. Keep new code inside that scope rather than adding globals.

Key areas, roughly in file order:

- **DOM references**: `const x = document.getElementById(...)` block near the top of the script. Add new element lookups here.
- **Storage keys**: `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`, all prefixed `skyfighter.`.
- **Adaptive performance**: `trackPerf` lowers/raises a `quality` level (0–2) based on average frame time.
- **Tuning data (plain objects/arrays, the main place to balance the game)**:
  - `DIFFICULTIES`: spawn rates, enemy speed, enemy shot chance, starting lives and bombs, boss HP multiplier.
  - `KILLS_PER_STAGE`: kills needed to advance a stage.
  - `THEMES`: sky gradients, cloud/sun colors, and names per stage.
  - `ENEMY_TYPES`: `grunt`, `interceptor`, `tank` (size, HP, speed, score, minimum stage).
  - `BOSSES`: name, colors, and HP multiplier per boss.
  - `BOSS_PATTERNS` (~line 1372): boss attack patterns built from `fire*` helpers.
- **Audio**: a lazily created `AudioContext` (`ensureAudio`), with `beep` and `noiseBurst` helpers and an `sfx` object. Audio must only start after a user gesture.
- **Input**: keyboard (`keys` map, `keydown`/`keyup`), mouse on the canvas, and touch joystick plus FIRE and BOMB buttons.
- **Game state and loop**: `resetGame`, `update(dt)`, the draw functions (`drawPlane`, `drawBossShip`, and others), and a `requestAnimationFrame` `loop`. Pausing is handled by `togglePause` and the `paused` flag.
- **Persistence**: best score is written to `localStorage` when a run ends. Mute, difficulty, and reduced-motion preferences are also stored there.

Controls to keep consistent with the on-screen hint text (`#controlsHint`): arrows/WASD move, Space fires, X or Shift drops a bomb, P or Esc pauses. Mouse steers and clicks to fire.

## Conventions

- **Single file**: keep the game in `index.html`. Do not split out JS/CSS files or add a build step unless the user asks.
- **No dependencies**: use only browser-native APIs. Do not add CDN libraries.
- **Style**: match the existing code. Two-space indentation, single quotes in JS, `const`/`let` (no `var`), camelCase names, and `UPPER_SNAKE_CASE` for constant tables.
- **Balance changes**: prefer editing the tuning objects above rather than hard-coding numbers in logic.
- **Accessibility**: respect `prefers-reduced-motion` (the `reducedMotion` flag and `reduced-motion` body class). Keep the `aria-live` announcer (`announce`) in use for state changes that screen-reader users need to hear.
- **Storage**: any new `localStorage` key should use the `skyfighter.` prefix and be wrapped if it could throw (for example in private browsing).

## Git workflow

- Develop on the branch assigned for the session. Do not push to other branches without explicit permission.
- Commit messages: a short imperative summary line, then a body explaining the why when it isn't obvious.
- Do not create pull requests unless the user explicitly asks for one.
- Do not commit local-only files such as editor settings or `.env` files.
