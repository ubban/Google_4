# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free web project. Its only real content is
**Sky Fighter**, a Raiden-style vertical shoot-'em-up rendered on an HTML5
canvas, delivered as a single self-contained file: `index.html`.

| File        | Purpose                                                        |
|-------------|----------------------------------------------------------------|
| `index.html`| The entire game: markup, CSS (`<style>`), and JavaScript (`<script>`). |
| `README.md` | Minimal placeholder (title only).                              |

There is no build step, no package manager, no test suite, and no external
network dependencies (no CDN scripts, fonts, or stylesheets). The only inline
resource is a data-URI SVG favicon.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any
  static server (for example `python3 -m http.server`).
- There is nothing to install or compile. Do not add a build toolchain or
  external dependencies unless the user explicitly asks for one.
- Verify changes by loading the page in a browser and playing through the
  relevant flow (menu, start, difficulty, combat, boss, game over). Syntax
  errors in the inline script will stop the whole game, so check the browser
  console after edits.

## Architecture of `index.html`

The file is organized top-to-bottom as:

1. **`<head>` / `<style>`**: all CSS, including the HUD (pill-style hearts,
   bombs, score), the glassmorphic overlay card, combo/stage banners, screen
   shake and hit-flash effects, and the low-health vignette.
2. **`<body>` markup**: the HUD elements, overlay (title, stats, start
   button), touch controls (joystick zone, fire and bomb buttons), and the
   `<canvas id="gameCanvas">`.
3. **One IIFE `<script>`** (`'use strict'`) that holds all game logic. Nothing
   is exported to `window`; keep new code inside this closure.

Major sections inside the script, in order:

- **DOM references and storage keys.** Persisted keys are prefixed
  `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`).
- **Adaptive performance.** `trackPerf` samples frame times and steps a
  `quality` level (0 full, 1 medium, 2 low) to shed effects on slow devices.
- **Tuning tables.** `DIFFICULTIES` (spawn rate, enemy speed, shot chance,
  lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (six
  background palettes cycled per stage), `ENEMY_TYPES` (grunt, interceptor,
  tank), and `BOSSES` (six boss designs, each with an `hpMul`).
- **Audio.** Web Audio synthesis only (`beep`, `noiseBurst`, and the `sfx`
  object). No audio files are loaded. `ensureAudio()` must run from a user
  gesture before sound plays. `muted` is persisted.
- **Input.** Keyboard (`keys` map), mouse (canvas aim/fire), and touch
  (joystick plus fire/bomb buttons). Pause and mute have their own buttons.
- **Game state and loop.** `resetGame()` initializes state; `update(dt)` runs
  simulation; `draw()` renders; `loop(now)` drives both via
  `requestAnimationFrame`. Simulation is delta-time based.
- **Weapons and power-ups.** `fireWeapon()` implements the Vulcan/Laser
  systems with three power levels. `applyPowerUp()` handles weapon level,
  bomb, and extra life pickups (`maybeSpawnPowerUp`).
- **Bombs.** `useBomb()` clears enemy bullets and enemies on screen and deals
  fixed damage to the boss.
- **Bosses.** `spawnBoss()`, `updateBoss()`, and `killBoss()`. Attack
  patterns are defined in `BOSS_PATTERNS` (radial, aimed spread, columns,
  spiral, cross, seeded homing, double ring).
- **Scoring.** `addScore()` applies a kill-chain multiplier; `breakChain()`
  resets it when the player is hit.
- **Lifecycle.** `loseLife()`, `endGame()`, `togglePause()`, and the
  start-button handler that begins a run.
- **Responsive scaling.** Logical resolution is `BASE_W = 480`, `BASE_H = 720`;
  `resize()` scales the canvas to fit the viewport.

## Conventions

- **Single file.** Keep the game in `index.html` unless the user asks for a
  split. New CSS goes in the existing `<style>` block; new JS goes inside the
  existing IIFE.
- **Naming.** Use `camelCase` for functions and variables, `UPPER_SNAKE_CASE`
  for constant tables and storage keys, and the existing `STORAGE_*` prefix
  pattern for anything persisted.
- **Persistence.** Store new settings in `localStorage` under the
  `skyfighter.` prefix, and read them with a safe default, as the existing
  code does.
- **Tuning changes.** Balance numbers live in the tables near the top of the
  script (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `KILLS_PER_STAGE`). Prefer
  editing those tables over hard-coding values in logic.
- **Accessibility.** Respect `prefers-reduced-motion` (the `reducedMotion`
  flag gates screen shake and similar effects). Announce important state
  changes through the `srLive` live region via `announce()`.
- **Time-based motion.** Movement and timers use the `dt` passed to
  `update()`. Do not tie gameplay speed to frame count.
- **Keep the DOM and canvas in sync.** HUD updates go through the existing
  helpers (`renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`),
  not ad-hoc DOM writes from new code.

## Git and workflow

- Development branch for this repo: `claude/gifted-tesla-f1n1wm`. Commit and
  push there. Do not push to `main` without explicit permission.
- Write clear commit messages that describe the gameplay or code change.
- Do not open a pull request unless the user explicitly asks for one.

## Maintaining this file

Update this CLAUDE.md when the structure changes in a way future sessions
would need to know about: new files, a new build or test step, moved sections,
or renamed storage keys. Keep it factual and short; do not record one-off
task details here.
