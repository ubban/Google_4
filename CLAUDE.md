# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A single-page HTML5 canvas game, **Sky Fighter** (a Raiden-style vertical shoot-em-up), in one file: `index.html` (~1,670 lines). `README.md` is a placeholder with no setup instructions.

There is no build step, package manager, test suite, linter, or CI config. Nothing to install.

## Running it

- Open `index.html` directly in a browser, or serve the directory with any static server.
- Verify changes by playing the game in a browser. There are no automated tests to run.

## File layout (`index.html`)

- **`<style>` (lines 10–359):** all CSS, including the HUD pills, the glassmorphic overlay card, touch controls, and the reduced-motion and low-health effects.
- **`<body>` (lines 361–421):** the canvas (`#gameCanvas`), the HUD elements, the start/pause overlay, and the touch controls. Element IDs are referenced by name from the script.
- **`<script>` (lines 422–1667):** one IIFE with `'use strict'`. Nothing is exposed on `window`. Sections, in order:
  1. DOM lookups and `STORAGE_*` keys
  2. Adaptive performance (`trackPerf` drops render quality when frame times are slow)
  3. Tuning tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`
  4. Persisted settings (best score, mute, difficulty, reduced motion)
  5. Audio (`ensureAudio`, `beep`, `noiseBurst`, the `sfx` table)
  6. HUD helpers (hearts, bombs, combo pop, stage banner, screen shake)
  7. Resize and input (keyboard, touch joystick, mouse)
  8. Game state: `resetGame`, `update(dt)`, `applyPowerUp`, `useBomb`, `fireWeapon`
  9. Boss patterns: `BOSS_PATTERNS` and the `fire*` helpers, `updateBoss`, `killBoss`
  10. Rendering: `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`
  11. Main loop (`loop(now)`, `requestAnimationFrame`) and start button wiring

## Game design facts

- **Difficulty** (`DIFFICULTIES`): `easy`, `normal` (default), `hard`. Each sets spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and a boss HP multiplier.
- **Stages:** a stage ends after `KILLS_PER_STAGE` (18) kills. Each stage triggers a boss from `BOSSES` (six bosses, cycled). Each stage also changes the background from `THEMES`.
- **Enemies** (`ENEMY_TYPES`): `grunt` (1 HP), `interceptor` (fast, weaving), `tank` (4 HP, from stage 2).
- **Weapons:** `vulcan` and `laser`, each with 3 levels. A weapon power-up raises the level, and past level 3 it switches weapon.
- **Bombs:** limited per life, clear the screen, and damage bosses.
- **Score:** kill chain multiplier (`addScore`, `breakChain`).
- **Persistence:** `localStorage` keys prefixed `skyfighter.` (best score, mute, difficulty, reduced motion). Changing a key name resets those saved values for players.

## Controls (keep in sync with `#controlsHint` in the HTML)

- Keyboard: Arrows/WASD move, Space fire, X or Shift bomb, P or Esc pause.
- Mouse: move to steer, click to fire.
- Touch: drag left side to fly, tap FIRE, tap BOMB.

If you change a binding, update the `keydown` handler and the `#controlsHint` text together.

## Conventions

- Keep it as a single self-contained file unless the user asks for a split. Don't add a build step or dependencies without a request.
- Tuning values live in the constant tables near the top of the script. Prefer changing those over hard-coding numbers in logic.
- Audio is generated with the Web Audio API. Don't add audio files.
- Respect `reducedMotion` for any new visual effect that shakes, flashes, or moves the screen.
- The game loop uses delta time (`dt`). New movement or timers should use it too.
- Be careful with the `localStorage` keys; they are player data.

## Verifying changes

1. Open `index.html` in a browser and check the browser console for errors.
2. Play through at least one stage to a boss on `normal`.
3. For HUD or layout changes, check a narrow (mobile) viewport and the touch controls.
4. For changes to difficulty or spawning, check all three difficulty settings.

## Git

- Development branch for this task: `claude/gifted-tesla-z5gf39`.
- Commit messages should describe the gameplay or code change, with a short body where helpful.
