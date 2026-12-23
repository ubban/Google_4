# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs in the browser. The whole game is a single self-contained file, `index.html`, with inline CSS and one inline `<script>` IIFE. There is no build step, no bundler, no package manager, and no external dependencies.

Other files:

- `README.md` - minimal project readme (title only).
- `index.html` - the entire game (about 1,670 lines).

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

There are no tests, linters, or build commands configured. Verify changes by loading the page and playing it (or by a headless browser check if one is available).

## Code layout (inside `index.html`)

- **Markup (lines ~362-420):** `#container` holds the `#gameCanvas`, HUD (`#hud`, `#topBar`, `#bossBarWrap`), combo and stage banners, touch controls (`#touchControls` with joystick, fire, and bomb buttons), and the `#overlay` start / pause / game-over card.
- **Styles (lines ~10-361):** a single `<style>` block. Layout is designed around a 480x720 logical playfield (`BASE_W`, `BASE_H`) that is scaled to fit the viewport in `resize()`.
- **Script (lines ~422-1668):** one IIFE with `'use strict'`. Major sections, in order:
  - DOM references and storage keys (`STORAGE_*`).
  - Adaptive performance (`trackPerf`): drops a `quality` level (0 full, 1 medium, 2 low) when frame time is high.
  - Tuning tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled per stage).
  - Audio: a lazily created `AudioContext` (`ensureAudio`) with synthesized `beep` and `noiseBurst` sound effects. Mute state is persisted.
  - Input: keyboard, touch joystick, and mouse handlers.
  - Game state and logic: `resetGame`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `fireWeapon`, `useBomb`, `update(dt)`, `updateBoss(dt)`, the boss attack patterns in `BOSS_PATTERNS`, `loseLife`, `endGame`, `togglePause`.
  - Rendering: `draw()` and the helpers `drawPlane`, `drawBossShip`, `drawClouds`.
  - Main loop: `loop(now)` calls `update` then `draw` each frame, with `dt` clamped to 0.05 s. It is driven by `requestAnimationFrame`.

## Game mechanics reference

- **Controls:** Arrow keys or WASD to move; Space (or hold the fire button) to shoot; X or Shift to drop a bomb; P or Escape to pause. Touch devices get an on-screen joystick plus fire and bomb buttons.
- **Difficulty:** easy, normal (default), and hard. Each sets spawn rate, enemy fire chance, enemy speed, starting lives, starting bombs, and boss HP multiplier.
- **Stages:** reaching `KILLS_PER_STAGE` (18) kills in a stage triggers a boss fight (`spawnBoss` after a short warning). Defeating the boss (`killBoss`) advances the stage, which changes the theme and boss.
- **Power-ups** (dropped from enemies, `maybeSpawnPowerUp`): life, bomb, and weapon. A weapon power-up raises `player.level` (1 to 3, which widens the spread and adds lanes in `fireWeapon`); at level 3 it instead switches between `vulcan` and `laser` and resets the level to 1 (`applyPowerUp`).
- **Scoring:** base points per enemy type, multiplied by a combo multiplier that resets via `breakChain()`.
- **Persistence:** `localStorage` keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, and `skyfighter.reducedMotion`.
- **Accessibility:** a reduced-motion setting, which defaults to the user's `prefers-reduced-motion` preference, and a `#srLive` ARIA live region used by `announce()` for screen readers.

## Conventions

- Keep the game in a single file unless the user asks for a restructure. Do not add a build system, framework, or npm dependencies without explicit approval.
- Keep the IIFE and `'use strict'` wrapper intact. New globals should not be added to `window`.
- Put gameplay constants in the existing tuning tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding numbers in logic.
- Use the existing storage key prefix `skyfighter.` for any new persisted setting.
- Any new user-facing status message for assistive tech should go through `announce()`.
- Keep the performance budget in mind: the frame loop runs every frame, so avoid per-frame allocations in hot paths, and respect the `quality` level when adding effects.
- Match the existing style: 2-space indentation, single quotes in JS, `const`/`let`, and small named helper functions.

## Git workflow

- Development branch for this work: `claude/gifted-tesla-k5f3d9`. Push there with `git push -u origin claude/gifted-tesla-k5f3d9`. Do not push to other branches without explicit permission.
- Do not create a pull request unless the user explicitly asks for one.
- Commit messages should be short and imperative (see history: `Add Sky Fighter: ...`).
