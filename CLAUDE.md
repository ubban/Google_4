# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single-page HTML5 canvas game.

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (inline `<script>`, wrapped in an IIFE with `'use strict'`).
- `README.md` — minimal placeholder.

There is no build step, package manager, bundler, test suite, or linter. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, e.g.:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

Test changes by loading the page in a browser and playing. Check both desktop (keyboard/mouse) and mobile (touch controls) layouts when touching UI or input code.

## Code layout inside `index.html`

- **Markup**: `#container` holds `<canvas id="gameCanvas">`, the HUD (`#hud`, hearts, bombs, weapon, multiplier), the overlay card (`#overlay`) for the title, pause, and game-over screens, touch controls (`#touchControls`, `#moveZone`, `#fireBtn`, `#bombBtn`), and an `aria-live` region (`#srLive`) for screen-reader announcements.
- **Config constants** (near the top of the script):
  - `DIFFICULTIES` — per-difficulty spawn rates, enemy speed, shoot chance, starting lives/bombs, and boss HP multiplier (`easy`, `normal`, `hard`).
  - `KILLS_PER_STAGE`, `THEMES` (per-stage sky/cloud palettes), `ENEMY_TYPES`, `BOSSES`, and `BOSS_PATTERNS` (boss bullet-pattern functions such as radial, spread, spiral, cross, homing, double ring).
  - `STORAGE_*` keys (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`).
- **Audio**: a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, `sfx`). Audio is created lazily on the first user gesture; keep that behavior so browsers don't block playback.
- **State and loop**: module-level `let` variables (`score`, `lives`, `running`, `paused`, `gameOver`, …) reset by `resetGame()`. `update(dt)` advances the simulation, `draw()` renders, and `loop(now)` drives both via `requestAnimationFrame`.
- **Gameplay systems**: weapons (`fireWeapon`, Vulcan/Laser with 3 power levels), smart bombs (`useBomb`), power-ups (`maybeSpawnPowerUp`, `applyPowerUp`), kill-chain score multiplier (`addScore`, `breakChain`), stage progression, and bosses (`spawnBoss`, `updateBoss`, `killBoss`).
- **Lives/end state**: `loseLife()`, `endGame()`, `togglePause()`.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not introduce external dependencies or CDN scripts without a clear reason.
- Keep the file a single, dependency-free HTML page that works offline.
- Persist player settings and the best score only through the `STORAGE_*` keys, and wrap `localStorage` access where failure is possible (it can throw in some privacy modes).
- Respect the reduced-motion setting (`reducedMotion`, which defaults from `prefers-reduced-motion`): `screenShake` scales its magnitude and duration down, and `flashHit`/`flashBomb` return early. New screen effects should follow the same pattern.
- Preserve accessibility hooks: announce major state changes through `announce()` and keep ARIA labels/titles on buttons.
- Keep the game responsive: the canvas is sized by `resize()` against `BASE_W` × `BASE_H` (480 × 720) and must still fit phone screens with no page scroll (`overflow: hidden` on `html, body`).
- Input: keyboard (arrows/WASD, Space fire, X/Shift bomb, P/Esc pause), mouse (move + click to fire), and touch (left drag joystick, FIRE and BOMB buttons). Changes to one input path should be checked against the others.
- Match the existing code style: 2-space indentation, single quotes in JS, `const`/`let`, and small named functions.

## Git workflow

- Develop on the branch designated for this session (currently `claude/gifted-tesla-ft1yal`). Do not push to other branches without explicit permission.
- Commit only when asked. Do not open a pull request unless the user explicitly asks for one.
- Commit messages: a short imperative summary line, optional body explaining the why.

## Working in this repo

- Prefer small, focused edits to `index.html` with `Edit` rather than rewriting the file.
- Before large refactors, confirm the intended scope with the user.
- Do not add test or build tooling, lockfiles, or generated artifacts unless requested.
