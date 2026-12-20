# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project containing **Sky Fighter**, a Raiden-style vertical shoot-'em-up rendered on an HTML5 `<canvas>`.

- `index.html` — the entire game: markup, inline `<style>`, and one inline `<script>` (wrapped in an IIFE, `'use strict'`).
- `README.md` — minimal project readme.

There is no build system, package manager, test suite, or bundler.

## Running the game

Open `index.html` directly in a browser. No server or install step is required.

## Code layout inside `index.html`

- **Config constants** near the top of the script: `DIFFICULTIES` (easy / normal / hard tuning for spawn rate, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`.
- **Persistence** uses `localStorage` with keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Keep new keys under this prefix.
- **Audio** is synthesized with the Web Audio API (`beep`, `noiseBurst`); there are no audio asset files.
- **Game loop**: `update(dt)` then `draw()`, driven by `requestAnimationFrame` in `loop(now)`. `dt` is clamped to 0.05s.
- **Weapons and bombs**: `fireWeapon`, `useBomb`, `applyPowerUp`.
- **Bosses**: `BOSS_PATTERNS` (bullet-pattern generators), `updateBoss`, `killBoss`, `drawBossShip`.
- **Input**: keyboard via `window` `keydown`, mouse/touch via pointer events, plus an on-screen joystick and fire/bomb buttons for touch.
- **Rendering**: `resize()` scales the canvas against `BASE_W` × `BASE_H` (480 × 720).

## Conventions

- Keep the game as a single self-contained `index.html`. Do not introduce a build step, framework, or package manager unless the user asks for it.
- Do not add external script or stylesheet dependencies without the user's approval.
- Preserve the IIFE and `'use strict'` wrapper; keep new state inside it rather than on `window`.
- Respect the existing `reducedMotion` and `muted` settings when adding visual effects or sounds.
- Keep touch and keyboard controls working together; test changes to input on both where possible.

## Git workflow

- Develop on branch `claude/gifted-tesla-g7o82s`. Push to no other branch without explicit permission.
- Do not create a pull request unless the user explicitly asks for one.
- Commit messages should be concise and describe the gameplay or code change.
