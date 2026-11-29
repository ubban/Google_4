# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a small static web project. Its only game is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser.

- `index.html`: the entire game. HTML, CSS, and JavaScript in one file (~58 KB), with no build step, no dependencies, and no package manager.
- `README.md`: a stub. Keep it short.

There is no test suite, linter, or CI configured.

## Running it

No build is needed. Open `index.html` directly in a browser, or serve the folder with any static server (for example `python3 -m http.server` from the repo root) and visit `http://localhost:8000`.

## Layout of `index.html`

1. **`<style>`** (roughly lines 10–361): all CSS. HUD, overlay card, touch controls, and the reduced-motion variant (`body.reduced-motion`).
2. **Markup** (roughly lines 362–421): `#container` holds the `#gameCanvas` canvas, HUD elements (`#hud`, `#bossBarWrap`, `#comboPop`, `#stageBanner`), touch controls (`#touchControls`), and the start/pause `#overlay`.
3. **`<script>`** (roughly lines 422 onward): one IIFE with `'use strict'`. Sections, in rough order:
   - DOM lookups and constants: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (background palettes per stage), `ENEMY_TYPES`, `BOSSES`.
   - Persistence keys (`skyfighter.*` in `localStorage`): best score, mute, difficulty, reduced motion.
   - Audio: a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`). Audio is created lazily, after a user gesture.
   - Input: keyboard (`keys` map), touch joystick and buttons, and mouse steering on the canvas.
   - Game state and flow: `resetGame`, `togglePause`, `useBomb`, stage progression, and the boss fight.
   - Rendering: `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()`.
   - Simulation: `update(dt)`, `updateBoss(dt)`, `spawnEnemy`, `spawnBoss`, `spawnExplosion`.
   - Main loop: `loop(now)`, which drives `update` and `draw` each frame.

Shared state lives in top-level `let`/`const` inside the IIFE. Nothing is exported.

## Controls (keep the in-game hint in sync)

- Keyboard: Arrows or WASD to move, Space to fire, X or Shift to use a bomb, P or Esc to pause.
- Mouse: move to steer, click to fire.
- Touch: drag on the left zone to fly, tap FIRE, tap BOMB.

The control hint is in `#controlsHint` (around line 417). Update it whenever bindings change.

## Conventions

- **Single file.** Keep the game in `index.html` unless the user asks for a split. Don't add a build system, bundler, or framework.
- **Plain JS and CSS.** Use ES2015+ features already in use (`const`/`let`, arrow functions, template literals). No transpilation.
- **Naming.** Constants are `UPPER_SNAKE_CASE`. Functions and variables are `camelCase`. DOM element variables match their `id`.
- **Frame timing.** Movement and spawn logic take `dt` from the loop. Don't hard-code per-frame step sizes.
- **Persistence.** Read and write `localStorage` through the `STORAGE_*` constants. Wrap access in `try/catch` if you add new storage, since it can throw in private windows or when site data is blocked. The current code does not do this, so treat it as a known gap when touching those lines.
- **Accessibility.** Announce important state changes through `announce()` (the `#srLive` live region). Respect `reducedMotion` for screen shake, flashes, and similar effects.
- **Responsiveness.** The canvas is authored at `BASE_W = 480`, `BASE_H = 720` and scaled by `resize()`. Keep HUD and touch layout working on phone-sized screens.

## Making changes

- Read the relevant section before editing. The file is large, so search with `grep -n` for function names instead of reading it all.
- Verify changes in a real browser. Load the page, start a game, and exercise the feature. Test keyboard, mouse, and touch paths when input code changes.
- Check the browser console for errors after any change to the loop, rendering, or audio code.
- Keep diffs focused. Don't reformat unrelated code or reorder sections.

## Git

- Develop on the branch assigned for the session. Don't push to other branches without permission.
- Don't open pull requests unless the user asks.
- Commit messages: a short imperative subject line, with a body when the reasoning isn't obvious from the diff.
