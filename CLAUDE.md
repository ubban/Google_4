# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. It is a single self-contained file, `index.html`, with inline CSS and one inline `<script>` block (an IIFE) that drives a 2D canvas game loop. There is no build step, no bundler, no framework, and no external dependencies.

Files:

- `index.html` — the entire game (markup, styles, and logic).
- `README.md` — minimal project readme.
- `CLAUDE.md` — this file.

## Running and testing

- There is no package manager setup, build, lint, or test suite. Do not invent npm/yarn commands.
- To run the game, open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`) and visit it.
- Verify changes by loading the page and playing it. At minimum check: the start overlay renders, Start Game begins a run, the HUD updates, pause works, and the game-over overlay shows the score and best score.
- When you need a headless browser for checks, use the pre-installed Playwright/Chromium setup described in the environment instructions rather than installing a new browser.

## Architecture (inside `index.html`)

Layout of the file, top to bottom:

1. **`<style>`** — all CSS. Dark color scheme (`color-scheme: dark`). HUD is a centered pill row at the top; overlays use a glassmorphic card. Touch controls are hidden unless the device is detected as touch (`#touchControls.enabled`).
2. **`<body>`** — `#container` holds the `<canvas id="gameCanvas">`, the HUD (`#hud`), boss bar (`#bossBarWrap`), top buttons (`#topBar`: mute, reduced motion, pause), touch controls (`#touchControls`), and the start/pause/game-over overlay (`#overlay`).
3. **`<script>`** — a single IIFE with `'use strict'`. Sections, in order:
   - DOM lookups and storage keys.
   - Adaptive performance (`quality` 0/1/2, driven by `trackPerf`).
   - Static config: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (background palettes per stage), `ENEMY_TYPES`, `BOSSES`.
   - Persisted settings loaded from `localStorage`.
   - Audio: a lazily created `AudioContext` (`ensureAudio`) with synthesized `beep` / `noiseBurst` effects. Mute is persisted.
   - Rendering helpers: `drawPlane`, `drawBossShip`, explosions, HUD updates (`renderHearts`, `renderBombs`), screen shake, and flashes.
   - Input: keyboard (`keys` map, `keydown`/`keyup`), mouse steering on the canvas, a touch joystick, and FIRE/BOMB buttons. Keyboard/joystick input takes priority when active.
   - Game state and flow: `resetGame`, `update(dt)` (the per-frame simulation), `fireWeapon`, `useBomb`, `applyPowerUp`, `togglePause`, and the stage/boss progression.
   - Main loop: a `requestAnimationFrame` loop that calls `update` and then draws.

### Game rules to keep in mind

- **Difficulty** (`DIFFICULTIES`) sets spawn rates, enemy speed and shooting chance, starting lives, starting bombs, and a boss HP multiplier. Easy, Normal (default), and Hard.
- **Stages**: after `KILLS_PER_STAGE` (18) kills in a stage, the boss warning fires and `spawnBoss()` runs. Defeating the boss adds 500 points, increments `stage`, and resets `stageKills`. Themes are picked as `THEMES[(stage - 1) % THEMES.length]`. Enemy types are gated by `minStage`.
- **Bosses**: design is `BOSSES[(stage - 1) % BOSSES.length]`. HP is `(70 + stage * 35)` times the difficulty `bossHpMul` times the design `hpMul`.
- **Weapons** are Vulcan (default) and Laser (`player.weapon === 'laser'`), each with power levels that go up through power-ups.
- **Bombs** are limited per run and clear the screen; they also damage bosses.
- **Score** uses a kill-chain multiplier (`addScore`, `breakChain`).
- **Lives** are shown as hearts; at critical health the heart HUD pulses and the vignette flashes.

### Persistence

`localStorage` keys (use the existing constants; do not add ad-hoc keys):

| Constant | Key | Meaning |
| --- | --- | --- |
| `STORAGE_BEST` | `skyfighter.bestScore` | Best score across runs |
| `STORAGE_MUTE` | `skyfighter.muted` | `'1'` when muted |
| `STORAGE_DIFF` | `skyfighter.difficulty` | `easy` / `normal` / `hard` |
| `STORAGE_REDUCED` | `skyfighter.reducedMotion` | `'1'` / `'0'`; defaults to the OS `prefers-reduced-motion` setting if unset |

Every `localStorage` access should stay tolerant of failures (private mode, blocked storage). If you touch these reads or writes, keep them defensive.

## Conventions

- **Keep it a single file.** Add new CSS to the existing `<style>` block, new markup inside `#container`, and new logic inside the existing IIFE. Do not split into extra files, add a build step, or pull in libraries unless the user asks.
- **Vanilla JS only**, ES2017+ syntax as already used (`const`/`let`, arrow functions, template literals). Match the surrounding style: 2-space indent, single quotes in JS, `const` for config tables.
- **Keep the simulation frame-rate independent** by using the `dt` passed into `update(dt)`, not fixed per-frame increments, when adding new motion.
- **Respect reduced motion.** Screen shake, hit flashes, and the vignette pulse are gated by `reducedMotion`. New motion effects should follow the same gate.
- **Respect mute.** Route new sounds through the existing `beep` / `noiseBurst` helpers so the mute flag applies.
- **Accessibility.** Pause and status changes are announced through `announce()` into `#srLive`. Keep buttons labeled (`title` / text) and keep keyboard controls working alongside touch.
- **Mobile.** The viewport is locked (`user-scalable=no`, `touch-action: none`). Any new on-screen control must work with touch and must not conflict with the joystick zone.
- **Canvas size** is logically `BASE_W × BASE_H` (480 × 720) and scaled by `resize()` to fit the window. Draw in logical coordinates.

## Input reference

- Mouse: move to steer, click to fire.
- Keyboard: Arrows / WASD to move, Space to fire, X or Shift to bomb, P or Esc to pause.
- Touch: drag in the left zone to fly, FIRE and BOMB buttons on the right.

If you change a control, update the `#controlsHint` text in the start overlay to match.

## Making changes

- Read the relevant section of `index.html` before editing; the file is large, so search for the function or constant you need rather than reading it all.
- After a gameplay change, play a run end to end (start, fight a boss if reachable, pause/resume, bomb, game over) before reporting it done.
- Keep commits focused. Do not add a PR unless the user asks for one.
