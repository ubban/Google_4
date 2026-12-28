# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a single-file HTML5 canvas game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up.

- `index.html` — the entire game: inline `<style>`, markup, and one inline `<script>` IIFE (roughly lines 1–1669).
- `README.md` — placeholder; no real project docs yet.

There is no build step, no package manager, no test suite, and no linter configured. The game runs by opening `index.html` in a browser.

## Running and verifying

- Run: open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests. For gameplay changes, verify in a real browser (desktop keyboard and a touch/mobile viewport if the change touches controls or layout).
- Keep it a single self-contained file unless the user asks for a split. Do not add a bundler or framework without asking.

## Code structure (inside the `<script>`)

- **Config tables** near the top of the IIFE: `DIFFICULTIES` (spawn rate, enemy speed/fire chance, lives, bombs, boss HP multiplier), `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (six bosses, cycled by stage), `KILLS_PER_STAGE` (18).
- **Persistence** via `localStorage` keys prefixed `skyfighter.`: `bestScore`, `muted`, `difficulty`, `reducedMotion`. Keep these keys stable; changing them resets players' saved data.
- **Adaptive quality** (`trackPerf`, `quality` 0–2): frame-time sampling lowers visual detail when the frame rate drops.
- **Game state and loop**: `resetGame()`, `update(dt)`, `draw()`, and `loop(now)` driven by `requestAnimationFrame`. `dt` is clamped to 50 ms.
- **Weapons and bombs**: `fireWeapon()` (Vulcan/Laser, 3 power levels), `useBomb()` (clears the screen and damages bosses), `applyPowerUp()`.
- **Bosses**: `spawnBoss()` fires after `KILLS_PER_STAGE` kills, `updateBoss()` runs multi-pattern attacks from `BOSS_PATTERNS`, `killBoss()` advances the stage.
- **Audio**: a Web Audio `sfx` object built from `beep()` and `noiseBurst()`; audio starts only after a user gesture via `ensureAudio()`.
- **Input**: keyboard (arrows/WASD to move, Space or hold to fire, X / Shift for bomb, P / Esc to pause), mouse on the canvas, and on-screen touch controls (joystick, FIRE, BOMB).

## Conventions

- Plain ES2015+ JavaScript, `'use strict'`, `const`/`let`, no dependencies.
- Keep code inside the existing IIFE; don't add globals.
- Match the existing style: two-space indentation, single quotes in JS, aligned config objects.
- Respect the reduced-motion setting (`reducedMotion`) for any new screen shake, flash, or pulse effect.
- Any new HUD element needs to work at small viewport sizes (the HUD uses `clamp()` and wraps).
- Accessibility: announce important state changes through `announce()` (the `srLive` region).

## Git

- Development branch for this work: `claude/gifted-tesla-fjmhof`. Commit and push there.
- Do not open pull requests unless explicitly asked.
