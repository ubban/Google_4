# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a small, dependency-free web game: **Sky Fighter**, a Raiden-style vertical shoot-em-up. The whole game is a single self-contained file, `index.html` (~1,670 lines: inline `<style>`, markup, and one IIFE-wrapped `<script>`). Rendering is HTML5 Canvas 2D; audio is synthesized with the Web Audio API. There is no build step, no package manager, and no test suite.

Files:

- `index.html` – the entire game (markup, CSS, and JS).
- `README.md` – placeholder README (title only).
- `CLAUDE.md` – this file.

## Running the game

No build is needed. Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server` and visit `http://localhost:8000/index.html`). Serving over HTTP is recommended so `localStorage` behaves the same as in production.

## Code layout inside `index.html`

- **CSS** (`<style>`, ~lines 10–360): design tokens and layout for the HUD (pill-style hearts/bombs/score), glassmorphic overlay card, touch controls, boss health bar, and `.reduced-motion` overrides.
- **Markup** (~lines 360–420): `#gameCanvas`, HUD elements, `#overlay` (title/start/game-over card), difficulty buttons (`.diffBtn`), touch joystick (`#moveZone`, `#joystickBase`, `#joystickStick`), fire/bomb buttons, pause/mute/motion buttons, and an offscreen `#srLive` live region for screen readers.
- **Script** (`<script>`, starts ~line 422): one IIFE with `'use strict'`. Sections, in order:
  1. DOM references and storage keys (`skyfighter.*`).
  2. Adaptive quality (`trackPerf`, `quality` 0–2) that lowers effects when frame time is high.
  3. Tuning data: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`.
  4. Audio (`ensureAudio`, `beep`, `noiseBurst`, the `sfx` object). Audio is created lazily on the first user gesture.
  5. HUD and feedback helpers (hearts, bombs, combo pop, stage banner, screen shake, flash).
  6. Input: keyboard (`keys`), touch joystick, fire/bomb buttons, and mouse-to-move on the canvas.
  7. Game state: `resetGame`, `update(dt)`, spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), weapons (`fireWeapon`, `applyPowerUp`), bombs (`useBomb`), scoring and kill-chain multiplier (`addScore`, `breakChain`), `loseLife`, `endGame`, pause.
  8. Boss system: `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring), `updateBoss`, `killBoss`.
  9. Rendering: `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`, explosions.
  10. Main loop: `loop(now)` clamps `dt` to 0.05 s, calls `update` and `draw` only while running and not paused, then `requestAnimationFrame`. The loop starts once at the bottom of the script.

## Persistence

Settings and high score are stored in `localStorage` under these keys. Every read and write is a plain call with no try/catch, so keep that in mind if you touch them.

| Key | Value |
| --- | --- |
| `skyfighter.bestScore` | number |
| `skyfighter.muted` | `'1'` / `'0'` |
| `skyfighter.difficulty` | `easy` / `normal` / `hard` |
| `skyfighter.reducedMotion` | `'1'` / `'0'` (absent means follow `prefers-reduced-motion`) |

Changing a key name or value format will orphan existing players' saved data, so migrate deliberately if you do.

## Conventions

- **Single file.** Keep the game in `index.html` unless the user asks for a split. Do not add a bundler, framework, or npm dependencies without being asked.
- **Vanilla JS, ES2015+ syntax** as already used (`const`/`let`, arrow functions, template literals). Match the existing style: 2-space indent, single quotes in JS, semicolons, short helper functions.
- **Tuning lives in data tables.** Prefer adding or adjusting entries in `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`, and `BOSS_PATTERNS` over hard-coding numbers in logic.
- **Time-based motion.** Game logic uses `dt` in seconds (not frames). New movement, timers, and cooldowns should scale with `dt`.
- **Respect the reduced-motion and quality settings.** New particle or screen-shake effects should be skipped or reduced when `reducedMotion` is on or `quality` is above 0.
- **Accessibility.** Announce important state changes through `announce()` (the `#srLive` region). Keep buttons keyboard-reachable and labelled.
- **Touch and desktop parity.** Any new control needs both a keyboard/mouse path and a touch path (touch is handled by the joystick and the fire/bomb buttons, via `touchstart`/`touchend` listeners).
- **Canvas coordinates.** The logical play area is `BASE_W` × `BASE_H` (480 × 720); `resize()` scales it to the viewport. Use logical coordinates in game code.

## Verifying changes

There is no automated test suite or linter configured. Before calling a change done:

1. Open the page in a browser (or use the Playwright/Chromium setup available in this environment) and confirm there are no console errors on load.
2. Exercise the affected path: start a game, play a few seconds, and check the change, plus pause (`P` or `Escape`), bomb, and game over if they could be affected.
3. Check the touch layout at phone width if you touched CSS or the HUD.
4. For tuning changes, play at least one full stage on each difficulty you touched, or reason explicitly about the numbers you changed.

Say plainly in the final report which of these you actually ran.

## Git

- Development branch for this work: `claude/gifted-tesla-iujvtd`. Push there; do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
- Commit messages: short imperative subject, with a body when the change is non-trivial. Existing history uses descriptive bodies with bullet points for larger features.
- Never commit secrets or local settings (e.g. `.claude/settings.local.json`).

## Known gaps and notes

- `README.md` contains only a title line and a stray timestamp; it does not describe the game. Update it if documentation for players or developers is needed.
- The game uses no error handling around `localStorage`; in browsers with storage blocked, reads and writes can throw. Wrap them if that becomes a reported issue.
- There are no automated tests, linting, or CI in this repository.
