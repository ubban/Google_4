# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a single-page HTML5 canvas game. There is no build step, no bundler, no package manifest, and no test suite.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (inline `<style>`), and JavaScript (inline `<script>`). |
| `README.md` | Placeholder; only contains the repo name. |
| `CLAUDE.md` | This file. |

To run the game, open `index.html` in a browser. No server or install is needed.

## Architecture of `index.html`

- **Markup**: a `#container` wrapping a `<canvas id="gameCanvas">`, a HUD (`#hud` with score, best, multiplier, weapon, hearts, bombs), an overlay card (`#overlay`) for title, difficulty and game-over screens, a `#stageBanner`, `#comboPop`, `#vignette`, `#flash`, and touch controls (`#touchControls`, `#moveZone` joystick, `#fireBtn`, `#bombBtn`).
- **Script**: one IIFE with `'use strict'`. It has no modules and no globals beyond the DOM. Major sections, in order of appearance:
  - DOM references and `STORAGE_*` keys.
  - Adaptive performance (`trackPerf`) that steps a `quality` level (0/1/2) based on frame time.
  - Tuning tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`.
  - Audio: `ensureAudio`, `beep`, `noiseBurst`, `panFor`, with `EXPLODE_SFX` mapping enemy types to sounds. Audio is created lazily on first user gesture.
  - UI helpers: `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`, `announce` (screen-reader live region).
  - Layout and input: `resize` (fits a `BASE_W=480` x `BASE_H=720` logical canvas), joystick handlers, mouse/touch handlers, and a keyboard handler on `keys[e.code]`.
  - Game state: `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, `useBomb`, `applyPowerUp`, `loseLife`, `endGame`, `togglePause`.
  - Boss patterns: `BOSS_PATTERNS` and the `fire*` helpers (radial, aimed spread, columns, spiral, cross, homing, double ring), driven by `updateBoss` and `killBoss`.
  - Rendering: `draw`, `drawPlane`, `drawBossShip`, `drawClouds`.
  - Main loop: `loop(now)` uses `requestAnimationFrame`, clamps `dt` to 50 ms, and calls `update` then `draw` only while running and not paused.

## Persistence

Settings and best score are stored in `localStorage` under these keys. Keep the `skyfighter.` prefix when adding new keys.

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

## Conventions

- **Keep it single-file.** Add CSS to the existing `<style>` block and JavaScript to the existing IIFE unless the user asks for a restructure. Do not introduce a build tool, framework, or npm dependency without asking.
- **Tune through the tables.** Balance changes (enemy stats, difficulty, boss HP multipliers, stage length) belong in `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, and `KILLS_PER_STAGE`, not hard-coded in logic.
- **Use logical coordinates.** Game logic works in the `480 x 720` base space; `resize` handles scaling. Do not hard-code pixel sizes that bypass this.
- **Respect reduced motion.** Visual effects such as screen shake and flashes should honor `reducedMotion`, the same way existing effects do.
- **Keep the mobile and touch path working.** Every control reachable by keyboard or mouse also needs a touch path. The page sets `touch-action: none` and uses `user-select: none`, so avoid changes that reintroduce page scrolling or text selection.
- **Accessibility.** Announce important state changes through `announce()` so they reach the screen-reader live region.
- **Match the existing style.** Two-space indentation, single quotes in JavaScript, and `const`/`let` with no `var`.

## Verifying changes

There are no automated tests or linters configured. Verify changes by:

1. Opening `index.html` in a browser (or serving the directory with any static server) and checking the console for errors.
2. Playing through the affected path: start, fire, bomb, pause, lose a life, reach game over, and check that best score persists across reloads.
3. For layout or input changes, checking both a desktop viewport and a phone-width viewport with touch controls visible.

If a browser is not available, say so explicitly and verify by reading the code instead of claiming the behavior works.

## Git

- Develop on the branch set for this session (currently `claude/gifted-tesla-bybsh8`). Do not push to other branches without explicit permission.
- Do not create pull requests unless the user explicitly asks.
- Commit messages follow the existing style: a short imperative summary line, optionally followed by a body explaining the change.
