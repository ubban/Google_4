# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a single-page HTML5 canvas game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. There is no build system, package manager, or test suite.

- `index.html` — the entire game: markup, inline CSS (`<style>`), and inline JavaScript (`<script>`, wrapped in one IIFE).
- `README.md` — minimal project readme.

Open `index.html` directly in a browser to play. No server or install step is required.

## Repository layout and conventions

- Keep the game self-contained in `index.html`. Do not add external CDN dependencies, bundlers, or frameworks unless the user asks for them.
- Stay with vanilla JavaScript and the 2D canvas API. Audio uses the Web Audio API (`ensureAudio`, `beep`, `noiseBurst`).
- Config objects live near the top of the script: `DIFFICULTIES`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, `KILLS_PER_STAGE`. Prefer tuning values there over hard-coding magic numbers in update/draw logic.
- Persisted player settings use `localStorage` with keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Keep that prefix for new keys.
- Preserve accessibility hooks: the `srLive` live region (`announce()`), the `prefers-reduced-motion` handling, and the mute and pause controls.
- Keep touch support working. Touch controls (`#touchControls`, joystick, fire and bomb buttons) must keep functioning alongside the keyboard.

## Game architecture (inside `index.html`)

- **Main loop:** `loop(now)` drives `update(dt)` and `draw()` via `requestAnimationFrame`.
- **Performance scaling:** `trackPerf(dt)` tracks frame times and sets `quality` (0 full, 1 medium, 2 low).
- **Entities:** enemies (`spawnEnemy`), bosses (`spawnBoss`, `updateBoss`, `drawBossShip`), and explosions (`spawnExplosion`). Planes are drawn by `drawPlane`.
- **Stages:** progress is driven by kill count (`KILLS_PER_STAGE`). Each stage cycles through `THEMES`, and bosses come from `BOSSES`.
- **Difficulty:** `setDifficulty(name)` selects one of `easy`, `normal`, or `hard`. Difficulty controls spawn rates, enemy speed and fire chance, starting lives and bombs, and boss HP multiplier.

## Controls

- Move: Arrow keys or WASD.
- Fire: Space (hold for continuous fire).
- Smart bomb: X or Shift.
- Pause: P or Escape.
- Touch: on-screen joystick plus fire and bomb buttons.

## Working on this repo

- Make small, focused changes. Test by opening `index.html` in a browser, or with the Playwright setup described in the environment, and playing a few stages.
- After any gameplay change, check at least: a full run from start to game over, boss fights, pause and resume, mute, and difficulty switching.
- Respect the existing code style: 2-space indentation, `const`/`let`, and descriptive function names.
- Do not commit generated files, screenshots, or local tooling output.

## Git

- Develop on the branch assigned for the session. Do not push to other branches without explicit permission.
- Do not open pull requests unless the user asks for one.
