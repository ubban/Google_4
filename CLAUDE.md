# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. It is a single self-contained file:

- `index.html` (~1,670 lines): inline `<style>`, the HTML/HUD/overlay markup, and one inline `<script>` IIFE that holds all game logic, rendering, audio, and input.
- `README.md`: a one-line placeholder. Keep it accurate if you change how the project is described.

There is no build step, no package manager, no bundler, no test suite, and no linter configuration. Do not add these unless the user asks.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static file server (for example `python3 -m http.server` from the repo root) and visit it. No install step is required.

## Architecture (inside `index.html`)

The script is wrapped in an IIFE with `'use strict'`. Everything is private to that closure. Key areas, roughly in file order:

- **DOM references**: all elements are looked up once at the top by ID. If you rename or remove an element ID in the markup, update the matching `getElementById` call.
- **Persistence**: `localStorage` keys are prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Keep the prefix and reuse these keys rather than inventing new ones.
- **Adaptive quality**: `trackPerf` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low) to shed visual cost when frame rate drops.
- **Tuning tables**: `DIFFICULTIES` (spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier), `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (name and colors per boss), and `KILLS_PER_STAGE`. Balance changes usually belong here.
- **Audio**: a Web Audio synth. `ensureAudio()` must run from a user gesture before sound plays. Effects are built from `beep`, `noiseBurst`, and the `sfx` helpers. Respect the `muted` state.
- **Input**: keyboard (arrows/WASD to move, Space to fire, X or Shift for bomb, P or Esc to pause), mouse (move to steer, click to fire), and touch (left drag-joystick zone, FIRE and BOMB buttons). Keyboard state is tracked in a `keys` map by `e.code`.
- **Game state**: module-level `let` variables inside the IIFE (`score`, `lives`, `stage`, `kills`, `player`, `paused`, `gameOver`, and so on). `resetGame()` initializes a fresh run.
- **Systems**: `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, `useBomb`, `update(dt)`, `updateBoss(dt)`, `applyPowerUp`, and the boss attack patterns in `BOSS_PATTERNS` (radial, spread, spiral, cross, homing, and so on).
- **Rendering**: `draw()` renders each frame to the `<canvas id="gameCanvas">`. Helpers `drawPlane`, `drawBossShip`, and `drawClouds` produce the sprites procedurally with canvas primitives. There are no image assets.
- **Main loop**: `loop(now)` drives `update` and `draw` through `requestAnimationFrame`. Time steps use `dt`.
- **Accessibility**: `announce()` writes to a live region (`#srLive`). `reducedMotion` (honoring `prefers-reduced-motion` unless overridden) disables screen shake and similar effects.

## Conventions

- Keep the game as one self-contained HTML file unless the user asks for a split. Do not introduce external CDN dependencies, frameworks, or build tooling without an explicit request.
- Preserve the existing style: 2-space indentation, single quotes in JS, `const` by default, `let` for mutable state, and small named functions over large inline blocks.
- Keep the game logic inside the IIFE. Do not leak new globals onto `window`.
- Do not change the canvas logical size (`BASE_W = 480`, `BASE_H = 720`) without checking the `resize()` scaling, the HUD layout, and the touch control positions.
- When adding a sound, check it respects `muted`. When adding a screen effect, check it respects `reducedMotion`.
- Any new user-facing text should be announced through `announce()` when it matters to screen-reader users.

## Verifying changes

There are no automated tests. To verify a change:

1. Load `index.html` in a browser and start a run.
2. Exercise the changed path with both keyboard and, if relevant, touch controls.
3. Check the console for errors (a clean console is the baseline).
4. For balance changes, test at least easy, normal, and hard, since each difficulty scales the same systems differently.

If you have a headless browser available, a short Playwright script that loads the page, clicks `#startBtn`, and checks for console errors is a reasonable smoke test. Do not commit such a script unless the user asks for one.

## Git workflow

- Development happens on the branch the session specifies. Do not push to other branches without explicit permission.
- Commit messages should describe the gameplay or code change in the imperative mood, with a short summary line and a body for non-trivial work.
- Do not create pull requests unless the user explicitly asks for one.
