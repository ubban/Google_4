# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo ("Google_4" in `README.md`) contains **Sky Fighter**, a single-file, Raiden-style vertical shoot-'em-up built as an HTML5 canvas game.

- Entry point and only game source: `index.html` (~1,670 lines: inline `<style>`, markup, and one inline `<script>` IIFE).
- No build system, package manager, bundler, tests, or dependencies. Nothing to install.
- `README.md` is a placeholder and contains no setup instructions.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There is no automated test suite or linter. Verify changes by playing the game in a browser, including on a narrow/touch viewport when touching input or layout.

## File layout of `index.html`

1. **`<style>`**: all CSS. HUD is a pill-style bar; overlay is a glassmorphic card; touch controls are shown on touch devices.
2. **Markup**: `#container` holds the `#gameCanvas`, the `#hud` (score, best, multiplier, weapon, hearts, bombs), the boss bar, combo/stage banners, `#topBar` (mute, reduced-motion, pause), `#touchControls` (joystick zone, FIRE, BOMB), and `#overlay` (title, difficulty buttons, Start button).
3. **Script** (single IIFE, `'use strict'`). Roughly in this order:
   - DOM element references and `STORAGE_*` localStorage keys (`skyfighter.*`).
   - Audio: `ensureAudio()`, `beep()`, `noiseBurst()`, and the `sfx` table. Audio is synthesized with WebAudio; no audio files.
   - Config tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage palettes), `ENEMY_TYPES`, `BOSSES`.
   - Settings/UI helpers: mute, reduced motion, difficulty, `resize()` (fixed 480×720 logical canvas, scaled to fit), joystick, pointer mapping.
   - Game state: `resetGame()`, `update(dt)`, `draw()`, spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), weapons (`fireWeapon`, `applyPowerUp`), bombs (`useBomb`), scoring (`addScore`, `breakChain`).
   - Bosses: `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring) driven by `updateBoss(dt)`; `killBoss()`.
   - Flow: `loseLife()`, `endGame()`, `togglePause()`.
   - Rendering: `drawPlane`, `drawBossShip`, `drawClouds`, `draw()`.
   - Main loop: `loop(now)` uses `requestAnimationFrame`, clamps `dt` to 0.05 s, and calls `update` then `draw` only while running and not paused.

## Game mechanics (for reference when changing balance)

- **Difficulty** (`easy` / `normal` / `hard`): controls spawn rate, enemy speed, enemy shot chance, starting lives, starting bombs, and boss HP multiplier.
- **Stages**: after `KILLS_PER_STAGE` (18) kills a boss spawns (about 1.2 s later). Defeating the boss advances the stage. The stage number selects the `THEMES` entry (`(stage - 1) % THEMES.length`) and gates enemy availability via `minStage`.
- **Enemies**: `grunt`, `interceptor` (fast, weaving), `tank` (4 HP, from stage 2).
- **Weapons**: Vulcan and Laser, each with 3 power levels, upgraded by power-ups.
- **Bombs**: limited smart bombs that clear the screen and damage bosses.
- **Kill chain**: consecutive kills raise the score multiplier; `breakChain()` resets it.
- **Persistence**: best score is saved to `localStorage` under `skyfighter.bestScore`. Mute, difficulty, and reduced-motion preferences are also persisted. Reduced motion defaults to `prefers-reduced-motion` when no saved value exists.

## Controls

- Mouse: move to steer, click to fire.
- Keyboard: Arrows/WASD to move, Space to fire, X or Shift for bomb, P or Esc to pause.
- Touch: drag left zone to fly (virtual joystick), tap FIRE, tap BOMB.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not introduce a build step, framework, or external dependencies without asking.
- Match the existing style: 2-space indentation, `const`/`let`, arrow functions for callbacks, short helper functions, and comments only where non-obvious.
- Tuning values live in the config tables near the top of the script (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`, `KILLS_PER_STAGE`). Prefer changing those over hard-coding numbers in logic.
- Any new `localStorage` key should use the `skyfighter.` prefix and be declared alongside the existing `STORAGE_*` constants.
- Preserve accessibility hooks: `aria-live` announcements via `announce()`, `aria-label`/`title` on icon buttons, and the reduced-motion path (`reducedMotion` gates screen shake, flashes, and pulses).
- Keep the game playable on touch devices. Any new control must work with both mouse/keyboard and touch.
- Mind performance in the render loop: avoid allocating large objects per frame and keep per-entity work O(1) where practical.

## Git

- Develop on the branch assigned to the session (currently `claude/gifted-tesla-xmrzw6`). Do not push to other branches without permission.
- Do not open a pull request unless explicitly asked.
- Commit messages in this repo use a short imperative subject line, followed by a body with bullet points describing user-visible changes.
- Do not commit secrets or local settings files.
