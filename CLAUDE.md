# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo (`ubban/Google_4`) is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas game.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS, and JavaScript in one file (~1,670 lines). |
| `README.md` | Minimal placeholder (repo title only). |

There is no build step, no package manager, no dependencies, and no test suite. Nothing needs to be installed.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by loading the game in a browser and playing through the affected behaviour. For headless checks, Playwright with Chromium works (see the environment notes).
- Check the browser console for errors after any change to the script.

## Architecture of `index.html`

The file has three sections, in order:

1. **`<style>`** (around lines 10–362): layout, HUD pills, glassmorphic overlay card, touch controls, vignette/flash effects, and the `.reduced-motion` class.
2. **`<body>` markup** (around lines 363–421): the `<canvas id="gameCanvas">`, HUD elements (score, best, multiplier, weapon, hearts, bombs, boss bar), the start/pause overlay, touch controls (joystick, FIRE, BOMB), and the `#srLive` live region for screen readers.
3. **`<script>`** (starts around line 422): one IIFE (`(function () { 'use strict'; ... })();`) containing all game logic. Nothing is exported to `window`.

### Script organisation

The script is grouped by comment headers and roughly these concerns:

- **Config constants:** `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (one palette per stage), `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`.
- **Persistence:** `localStorage` keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`.
- **Adaptive performance:** `trackPerf` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low).
- **Audio:** WebAudio synthesis only (`ensureAudio`, `beep`, `noiseBurst`, the `sfx` object). There are no audio files, so do not add asset fetches.
- **HUD and effects:** `renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`, `flashHit`, `flashBomb`.
- **Input:** keyboard (`keys` map), mouse (canvas steering and click-to-fire), touch joystick and buttons.
- **Game state and flow:** `resetGame`, `update(dt)`, `draw()`, `loop(now)` driven by `requestAnimationFrame`, `endGame`, `loseLife`, `togglePause`.
- **Combat:** `spawnEnemy`, `spawnBoss`, `fireWeapon` (Vulcan and Laser, levels 1–3), `useBomb`, `addScore` and the kill-chain multiplier (`breakChain`), `maybeSpawnPowerUp`, `applyPowerUp`.
- **Boss system:** each boss has a list of attack patterns in `BOSS_PATTERNS`. Pattern helpers (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`) build enemy bullets. `updateBoss` cycles them, and `killBoss` advances the stage.

### Key game rules

- The canvas logical size is `BASE_W` × `BASE_H` (480 × 720), scaled by `resize()`.
- Difficulty (`easy` / `normal` / `hard`) sets spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and a boss HP multiplier.
- Each stage lasts until `KILLS_PER_STAGE` (18) kills, after which a boss spawns (see `spawnBoss`, called with a short delay). Defeating the boss runs `killBoss`, which increments `stage` and resets the kill count. Themes cycle through `THEMES` with `(stage - 1) % THEMES.length`. Tank-type enemies first appear at stage 2 (`minStage`).
- Power-up drop table (in `maybeSpawnPowerUp`): extra life 6%, bomb 8%, weapon upgrade 20%. A weapon power-up past level 3 switches between Vulcan and Laser.
- Controls: mouse move/click, Arrow keys or WASD to move, Space to fire, X or Shift for bomb, P or Esc to pause. Touch uses a left-side drag joystick plus FIRE and BOMB buttons.

## Conventions

- **Keep it one file.** Put new CSS in `<style>`, markup in `<body>`, and code in the existing IIFE. Do not split into modules or add a bundler unless the user asks.
- **No external assets or CDNs.** Graphics are drawn with canvas primitives and audio is synthesised with WebAudio. Keep it that way so the page works offline.
- **Follow the existing style:** `const`/`let`, arrow functions for callbacks, 2-space indentation, single quotes in JS, and section headers using `// ---------- Name ----------`.
- **Respect accessibility hooks.** Preserve the reduced-motion toggle (which gates screen shake and flash), the `announce()` live-region helper for important state changes, and the keyboard and touch controls.
- **Keep the game loop frame-rate independent** by using the `dt` value passed to `update`.
- **Persistence keys are a public contract** with users' saved data. Do not rename the `skyfighter.*` keys without a migration.
- **Pause logic:** pausing is handled by `togglePause()`, and the loop only advances game state when `running && !paused`. New timed or moving state should live inside that gated path so it freezes during pause. Note that `setTimeout` callbacks (for example the delayed boss spawn) are not frozen by pause, so guard them with the `running` and `gameOver` checks as the existing code does.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-jdja4i`). Do not push to other branches without permission.
- Commit messages in this repo are short imperative summaries, with a longer body for feature work. Match that style.
- Do not open pull requests unless the user asks.

## Things to avoid

- Do not introduce a framework, build tool, or `package.json` without an explicit request.
- Do not commit secrets, credentials, or `.env` files.
- Do not change the canvas base resolution or the difficulty tables casually. These directly affect game balance and layout.
