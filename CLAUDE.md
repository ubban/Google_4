# CLAUDE.md

Guidance for working in this repository.

## What this is

**Sky Fighter** — a Raiden-style vertical shoot-'em-up, written as a single-page HTML5 canvas app. The whole game lives in `index.html` (HTML, CSS, and one inline `<script>` IIFE). `README.md` is a placeholder.

There is no build step, package manager, bundler, linter, or test suite. Do not add one unless asked.

## Running it

- Open `index.html` directly in a browser, or serve the directory with any static server.
- To verify a change, play it in a browser (desktop and a narrow/mobile viewport). Reading the code is not enough for gameplay, layout, or audio changes.

## File layout (`index.html`, ~1670 lines)

- **Lines ~1–362**: `<style>` — HUD pills, glassmorphic overlay card, touch controls, responsive layout, reduced-motion handling.
- **Lines ~363–421**: markup — `#gameCanvas`, HUD elements, overlay (title/difficulty/start), touch controls, bomb/fire buttons.
- **Lines ~422–end**: one `<script>` IIFE containing:
  - DOM refs and `STORAGE_*` keys (localStorage)
  - Config tables: `DIFFICULTIES`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`, `KILLS_PER_STAGE` (18)
  - Audio (`ensureAudio`, `beep`, `noiseBurst`), adaptive quality (`trackPerf`)
  - Input: keyboard (`keys`), touch joystick + fire/bomb buttons, mouse steering/firing
  - Game state and logic: `resetGame`, `update`, `spawnEnemy`, `spawnBoss`, `applyPowerUp`, `useBomb`, `fireWeapon`
  - Boss patterns: `BOSS_PATTERNS` and `fire*` helpers, `updateBoss`, `killBoss`
  - Rendering: `draw`, `drawPlane`, `drawBossShip`, `drawClouds`
  - Main loop: `loop(now)` (dt clamped to 0.05s), started with `requestAnimationFrame`

## Game rules to keep consistent

- **Controls**: mouse move steers, click fires; Arrows/WASD move; Space fires; X or Shift bombs; P or Esc pauses. Mobile: drag left side to fly, FIRE and BOMB buttons.
- **Difficulty** (`DIFFICULTIES`): easy / normal / hard set spawn rate, enemy speed, enemy fire chance, lives, starting bombs, and boss HP multiplier.
- **Stages**: each stage ends after `KILLS_PER_STAGE` kills and ends in a boss from `BOSSES`, cycling through `THEMES` for the sky.
- **Score**: kill-chain multiplier (`addScore`, `breakChain`). Best score persists in localStorage.
- **Weapons**: Vulcan and Laser, each with 3 power levels. Power-ups (weapon level, bomb, extra life) come from `maybeSpawnPowerUp`.
- **Bombs**: limited per difficulty; clear the screen and damage bosses.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Keep the no-dependency, no-build design.
- Constants go in the existing config tables near the top of the script, not inline magic numbers.
- Persist settings through the existing `STORAGE_*` keys, wrapped the same way the code does now.
- Respect `prefers-reduced-motion` and the reduced-motion toggle when adding screen effects (shake, flashes).
- Keep the layout working at phone width and in landscape. The canvas is scaled to fit at a fixed 480×720 logical size.
- Keep accessibility hooks (`announce()` into the `srLive` region) for meaningful state changes.
- Match the existing style: 2-space indent, `const`/`let`, arrow functions for callbacks, short section comments with `// ---------- Name ----------`.

## Git

- Develop on `claude/gifted-tesla-1ekpmh`. Do not push to other branches without permission.
- Do not open a pull request unless asked.
