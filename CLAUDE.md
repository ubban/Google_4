# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs entirely in the browser. The whole game is a single self-contained file, `index.html` (HTML, inline CSS, and one inline `<script>` IIFE that drives a `<canvas>`). `README.md` is a one-line placeholder.

There is no build step, package manager, test suite, or external dependency. Nothing is fetched from a CDN; the favicon is an inline SVG data URI.

## Running and checking changes

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`). No install step is needed.
- Verify gameplay changes by actually playing them in a browser, not only by reading the code. Check at least: the start overlay, a full stage, a boss fight, bomb use, pause, game over, and the difficulty buttons.
- Check the layout at phone width as well as desktop. The page uses touch controls (joystick, fire, and bomb buttons) and must not scroll.

## Code layout (`index.html`)

- **`<style>`** (around lines 10–362): dark color scheme, HUD pill, overlay card, and the responsive canvas layout.
- **`<body>`**: the `#gameCanvas` element, HUD, overlays (start, pause, game over), touch controls, and buttons (mute, motion, difficulty, pause).
- **Main `<script>`** (starts around line 422, wrapped in an IIFE):
  - `STORAGE_*` keys (`skyfighter.bestScore`, `.muted`, `.difficulty`, `.reducedMotion`) and the `localStorage` reads and writes.
  - Tuning tables: `DIFFICULTIES` (easy, normal, hard), `KILLS_PER_STAGE`, `THEMES` (one sky palette per stage), `ENEMY_TYPES`, and `BOSSES`.
  - Audio: a WebAudio `sfx` object built from `beep()` and `noiseBurst()`, with `ensureAudio()` to unlock the context on user gesture.
  - Input: keyboard (`keys[e.code]`), touch joystick, fire and bomb buttons, and mouse or pointer aiming on the canvas.
  - Game state and logic: `resetGame()`, `update(dt)`, weapons (`fireWeapon()`), power-ups (`applyPowerUp()`), `useBomb()`, scoring and combo chain (`addScore`, `breakChain`), `loseLife()`, `endGame()`, and `togglePause()`.
  - Boss system: `spawnBoss()`, `BOSS_PATTERNS` (radial, spread, columns, spiral, cross, homing, double ring), `updateBoss()`, and `killBoss()`.
  - Rendering: `draw()`, `drawPlane()`, `drawBossShip()`, `drawClouds()`, and particle effects. `loop(now)` is the frame driver.

Controls: arrow keys or WASD to move, Space to fire, X or Shift to use a bomb, P or Escape to pause.

## Conventions

- Keep the game as a single file unless the user asks for a split. Do not add a bundler, framework, or npm dependencies without asking.
- Tune gameplay through the existing tables (`DIFFICULTIES`, `THEMES`, `BOSSES`, `BOSS_PATTERNS`, `ENEMY_TYPES`) rather than hard-coding new magic numbers in the update or draw paths.
- Preserve the `localStorage` keys. Changing them silently resets players' best scores, mute, difficulty, and motion settings. Wrap any new storage access in try/catch, because storage can be blocked (for example in private windows).
- Respect `reducedMotion`: new screen shake, flashes, or particle-heavy effects should check it.
- Keep the audio unlock path (`ensureAudio()`) on user gestures. Browsers block audio that starts without one.
- Match the existing style: 2-space indentation, `const` and `let`, and short helper functions in the IIFE.

## Git

- Develop on `claude/gifted-tesla-ast37r`. Do not push to `main` without explicit permission.
- Do not open a pull request unless the user asks for one.
