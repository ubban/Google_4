# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs as a single-page HTML5 canvas game. The whole game lives in `index.html`: markup, CSS, and one inline `<script>` (an IIFE with `'use strict'`). There is no build step, no bundler, no package manager, and no test suite.

Files:

- `index.html` - the entire game (about 1,670 lines).
- `README.md` - a one-line placeholder.
- `CLAUDE.md` - this file.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example `python3 -m http.server`. No install step is needed.

## Code layout inside `index.html`

- **`<style>`** (about lines 10-360): dark-theme styles, HUD pills (`#hud`, `.stat`), hearts and bombs, the vignette and flash overlays, the touch controls, and the overlay card.
- **`<body>`** (about lines 360-421): the `#gameCanvas` canvas, the HUD, the overlay (title, stats, start button, difficulty buttons), the touch controls (`#touchControls`, `#moveZone`, `#fireBtn`, `#bombBtn`), and an `aria-live` region (`#srLive`) for screen readers.
- **`<script>`** (about lines 422-1669), in order:
  - DOM references and `STORAGE_*` keys (`skyfighter.*` in `localStorage`).
  - `announce()` for screen-reader messages, and `trackPerf()`, an adaptive quality tier (0 full, 1 medium, 2 low) driven by frame timing.
  - Tuning tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (one per stage, cycled), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses), and `BOSS_PATTERNS`.
  - Audio: `ensureAudio()`, `beep()`, `noiseBurst()`, and the `sfx` helpers. Audio is synthesized with WebAudio, and there are no audio files.
  - Input: keyboard, joystick and fire/bomb buttons for touch, and mouse on the canvas.
  - Game state and logic: `resetGame()`, `update(dt)`, `fireWeapon()`, `useBomb()`, `applyPowerUp()`, `updateBoss()`, `killBoss()`, `loseLife()`, `endGame()`, `togglePause()`.
  - Rendering: `draw()` and helpers such as `drawPlane()`, `drawBossShip()`, `drawClouds()`. `loop(now)` drives the frame loop through `requestAnimationFrame`.

## Game mechanics (as implemented)

- **Controls.** Move with arrow keys or WASD. Fire with Space, or hold the mouse or the fire button. Bomb with X or Shift. Pause with P or Escape. On touch devices, a joystick and buttons are shown (`isTouchDevice`).
- **Difficulty** (`easy`, `normal`, `hard`) sets lives, starting bombs, spawn rate, enemy shooting chance, enemy speed, and boss HP multiplier. The choice is saved to `localStorage`.
- **Weapons.** Two weapon types, `vulcan` and `laser`. The weapon power-up raises the weapon level from 1 to 3. Past level 3 it switches between `vulcan` and `laser` and resets the level to 1 (`applyPowerUp`).
- **Power-ups.** `life` (red), `bomb` (amber), and `weapon` (green). They drop from enemies.
- **Stages.** Each stage lasts `KILLS_PER_STAGE` (18) kills and then spawns a boss. The background theme changes with each stage.
- **Score.** A kill-chain multiplier (`addScore`, `breakChain`) increases score for consecutive kills.
- **Persistence.** The best score, mute state, difficulty, and reduced-motion preference are stored under `skyfighter.*` in `localStorage`.
- **Accessibility.** Reduced motion is honoured through `prefers-reduced-motion`, with a manual toggle. Screen-reader text goes through `announce()`.

## Conventions

- Keep the game as a single self-contained HTML file unless the user asks for a restructure. Do not add a build step, framework, or external runtime dependencies without asking.
- Keep tuning values in the existing constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding them in logic.
- Keep the `'use strict'` IIFE wrapper. Do not add new globals.
- Use the existing `localStorage` key prefix `skyfighter.` for any new persisted setting.
- Match the existing style: two-space indentation, single quotes in JavaScript, and `const`/`let` (no `var`).
- Any new input must work on both keyboard and touch, and any new visual effect must respect `reducedMotion`.

## Verifying changes

There are no automated tests or linters. To check a change:

1. Open `index.html` in a browser (or use the pre-installed Playwright Chromium) and confirm there are no console errors.
2. Play through at least one stage, a boss fight, and a game over. Check the HUD, pause, and the difficulty buttons.
3. For touch changes, test with device emulation, or check that the touch controls appear only when `isTouchDevice` is true.

## Git

- Development branch: `claude/gifted-tesla-5k5fh4`. Do not push to other branches without explicit permission.
- Commit messages should be short and imperative, with a body that explains what changed and why, following the style of the existing history.
