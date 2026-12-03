# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. The entire game is one self-contained file, `index.html` (inline `<style>` and `<script>`, drawn on a `<canvas id="gameCanvas">`). There are no external scripts, no bundler, and no package manager.

Files:

- `index.html` — the whole game (~1,670 lines).
- `README.md` — a minimal placeholder.
- `CLAUDE.md` — this file.

## Running and testing

- **Run:** open `index.html` directly in a browser. No server or install step is needed.
- **Build:** none.
- **Tests / lint:** none exist. Verify changes by playing the game in a browser (keyboard, and touch via device emulation if you touched touch controls). Check the browser console for errors.

## Code layout inside `index.html`

All game logic lives in one `<script>` block, roughly in this order:

- **DOM handles** (~L426–461): `const` lookups for every overlay, HUD, and touch-control element.
- **Persistence keys** (~L463–466): `localStorage` keys prefixed `skyfighter.` (best score, mute, difficulty, reduced motion).
- **Config tables** (~L485–516):
  - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rate, enemy speed, shot chance, starting lives and bombs, boss HP multiplier.
  - `KILLS_PER_STAGE`, `THEMES` (sky palettes, cycled per stage), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), and `BOSSES`.
- **Audio** (~L543–680): a lazily created `AudioContext` (`ensureAudio`) and synthesized sound effects (`beep`, `noiseBurst`, `sfx`). No audio files.
- **HUD and feedback** (~L680–750): hearts and bombs rendering, screen shake, flash effects, combo pop, stage banner, difficulty switching.
- **Layout and input** (~L753–860): `resize()` scales a fixed 480×720 logical canvas to the window (max scale 1.6×). Keyboard, mouse, and touch (virtual joystick plus fire and bomb buttons) input.
- **Simulation** (~L1022–1520): `spawnEnemy`, `spawnBoss`, `spawnExplosion`, `update(dt)`, `updateBoss(dt)`.
- **Rendering** (~L913–1020, ~L1507–1640): `drawPlane`, `drawBossShip`, `drawClouds`, `draw()`.
- **Main loop** (~L1640–1665): `loop(now)` driven by `requestAnimationFrame`. It also samples frame times through `trackPerf` and steps down a `quality` level (0 full, 1 medium, 2 low) when the frame rate drops.

## Controls (for manual testing)

- Move: arrow keys or WASD. Fire: Space (hold). Bomb: X or Shift. Pause: P or Escape.
- Mouse and touch control the ship position and fire; touch uses the on-screen joystick and buttons.

## Conventions

- Keep the game as a single file unless the user asks for a restructure. Don't add a build step, bundler, or framework.
- Keep the style of the surrounding code: vanilla JS, `const`/`let`, plain functions, semicolons, 2-space indent.
- Put tunable numbers in the config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding them in logic.
- Respect the reduced-motion setting: effects like screen shake and flashes should check `reducedMotion`.
- Keep the mute setting working: sound goes through `masterGain`/`sfx`, so new audio should use those helpers.
- Keep the UI usable at phone width. The canvas is scaled by `resize()`; don't introduce fixed-width layout that causes horizontal scrolling.
- Accessibility: announcements go through `announce()` (the `srLive` live region). Keep new overlay text and buttons labeled.

## Git

- Development branch: `claude/gifted-tesla-5xjucv`. Commit and push there; don't push to other branches without permission.
- Don't open a pull request unless the user asks.
- Don't commit secrets or local settings files.
