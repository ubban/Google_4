# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser on a single HTML canvas.

- `index.html` (~1,670 lines): the entire game. CSS is in a `<style>` block, markup in the body, and all game logic in one inline `<script>` IIFE (`'use strict'`). There is no build step, no bundler, no framework, and no external dependencies.
- `README.md`: placeholder title only.
- No tests, linter, package manager, or CI config exists yet.

## Running and verifying

- Open `index.html` directly in a browser, or serve the folder with any static server (e.g. `python3 -m http.server 8000`).
- There is no automated test suite. Verify changes by playing the game in a browser, checking the browser console for errors, and testing at both desktop and phone-sized viewports.

## Code layout inside `index.html`

The script is organized by comment banners and `const`/`function` groups. Keep new code in the matching section:

| Area | Key identifiers |
|---|---|
| DOM references | `canvas`, `overlay`, `scoreEl`, `startBtn`, … (all `getElementById` at top of script) |
| Persistence | `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (`localStorage` keys prefixed `skyfighter.`) |
| Adaptive quality | `quality`, `trackPerf()` (drops render quality when frame time is high) |
| Tuning data | `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS` |
| Audio | `ensureAudio()`, `beep()`, `noiseBurst()`, `sfx` (WebAudio synth; no audio files) |
| Input | keyboard (`keys`), mouse (`canvasPointFromEvent`), touch joystick (`joystickStart/Move/End`), FIRE/BOMB buttons |
| Game state | `resetGame()`, `update(dt)`, `applyPowerUp()`, `fireWeapon()`, `useBomb()`, `loseLife()`, `endGame()`, `togglePause()` |
| Spawning/bosses | `spawnEnemy()`, `spawnBoss()`, `updateBoss()`, `killBoss()`, `fire*` pattern helpers |
| Rendering | `draw()`, `drawPlane()`, `drawBossShip()`, `drawClouds()`, `spawnExplosion()` (canvas 2D, base resolution 480×720 scaled by `resize()`) |
| Loop | `loop(now)` via `requestAnimationFrame`; `dt` is clamped to 0.05 s |

## Conventions

- **Single file**: keep CSS, HTML, and JS in `index.html` unless the user asks to split it. Do not add a build system or dependencies without asking.
- **Vanilla JS only**: ES2017+ syntax is fine (arrow functions, `const`/`let`, template literals); do not introduce frameworks or transpilers.
- **Game tuning lives in data objects** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`). Prefer adding a new entry there over hard-coding numbers in logic.
- **Time-based updates**: movement and timers use `dt` (seconds). Do not tie speeds to frame count.
- **Accessibility**: respect the reduced-motion toggle (`reducedMotion`, `body.reduced-motion`) for shake/flash/pulse effects. Announce important state changes through `announce()` (the `srLive` live region). Keep the `aria-label`/`title` attributes on icon buttons.
- **Mobile**: any new control must work with the touch controls and fit the `touchControls` layout; the game must remain playable at phone width.
- **Persistence**: wrap `localStorage` reads/writes so the game still works when storage is unavailable (private mode, blocked site data).
- **Pause behavior**: game logic and drawing only run when `running && !paused`. New timed systems must respect this.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-8pzeka`). Do not push to other branches without permission.
- Commit only when asked. Keep commit messages short and descriptive, in the imperative mood (existing history: "Add Sky Fighter: Raiden-style vertical shoot-em-up game").
- Do not open a pull request unless the user explicitly asks for one.

## Things to avoid

- Do not commit secrets or local config files.
- Do not add network calls, analytics, or third-party scripts to the game without asking.
- Do not rewrite the game into multiple files or a framework as a side effect of an unrelated change.
