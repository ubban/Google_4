# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single-page HTML5 canvas game.

- `index.html` — the entire game: inline CSS, markup, and one inline `<script>` IIFE. No build step, no dependencies, no bundler.
- `README.md` — minimal placeholder.

There is no package manager, test suite, or linter configured. To run the game, open `index.html` in a browser (or serve the directory with any static server).

## Layout of `index.html`

Top to bottom:

1. `<head>` — meta tags, an inline SVG favicon, and a `<style>` block (dark `color-scheme`, glassmorphic overlay card, pill HUD, vignette/flash layers).
2. `<body>` — the HUD, overlay (title/pause/game-over), `#touchControls` for mobile, and a `<canvas id="gameCanvas">`.
3. One `<script>` block wrapped in `(function () { 'use strict'; ... })()`.

Inside the script, the code is organized by section comments and roughly these groups:

- **DOM refs and storage keys** — `STORAGE_*` constants (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`).
- **Tuning tables** — `DIFFICULTIES`, `THEMES` (stage backdrops), `ENEMY_TYPES`, `BOSSES`, `KILLS_PER_STAGE`, `BASE_W`/`BASE_H` (logical play area, 480×720).
- **Audio** — `ensureAudio`, `beep`, `noiseBurst`, and `EXPLODE_SFX`. Sound is synthesized with Web Audio; there are no audio files.
- **Input** — keyboard listeners, mouse/pointer steering and fire, and the touch joystick and buttons.
- **Game state and loop** — `resetGame`, `update(dt)`, `draw()`, and `loop(now)` (requestAnimationFrame-driven).
- **Weapons, power-ups, bombs** — `fireWeapon`, `applyPowerUp`, `useBomb`.
- **Bosses** — `BOSS_PATTERNS` (bullet patterns such as radial, spiral, cross, homing) plus `updateBoss` / `killBoss`.
- **Rendering helpers** — `drawPlane`, `drawBossShip`, `drawClouds`, explosions, screen shake.
- **Adaptive quality** — `trackPerf` lowers the quality level (0 full, 1 medium, 2 low) when frame time is high.

## Controls (keep the in-game hint in sync)

- Keyboard: Arrow keys or WASD move, Space fires, X or Shift drops a bomb, P or Esc pauses.
- Mouse: move to steer, click to fire.
- Touch: drag on the left to fly, tap FIRE, tap BOMB.

The control summary lives in `#controlsHint` in the markup. If you change a binding, update that text too.

## Gameplay facts worth knowing before editing

- Difficulty (`easy` / `normal` / `hard`) sets spawn rate, enemy speed, enemy fire chance, starting lives, starting bombs, and a boss HP multiplier.
- Each stage ends after `KILLS_PER_STAGE` (18) kills and then spawns a boss. Stages cycle through `BOSSES` and `THEMES`.
- Score uses a kill-chain multiplier (`addScore`, `breakChain`).
- Best score, mute, difficulty, and reduced-motion preference persist in `localStorage` under the `skyfighter.*` keys. Keep those reads and writes guarded, because storage can be unavailable.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split files. Do not introduce a build step or external dependencies without asking.
- Preserve the single-IIFE structure and `'use strict'`.
- Tuning numbers belong in the existing constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`) rather than scattered as magic numbers.
- Game logic is frame-rate independent through `dt`. Preserve that when adding timers or movement.
- Respect `reducedMotion` and the adaptive `quality` level when adding visual effects (particles, shake, flashes).
- Mobile support matters: keep `touch-action: none` on the play surface and keep the touch controls working.

## Verifying changes

There are no automated tests. For any gameplay or rendering change:

1. Open `index.html` in a browser (desktop and, if possible, a narrow viewport).
2. Play through the title, at least one stage transition, a boss fight, bomb use, pause/resume, and game over.
3. Check the browser console for errors.

A headless Chromium with Playwright is a reasonable way to smoke-test the page if a browser is not available.

## Git

- Develop on the branch assigned for this session; do not push to other branches without permission.
- Commit messages should be short imperative summaries describing the gameplay or code change.
