# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up rendered on an HTML5 canvas.

- The entire game lives in a single file: `index.html` (~1,670 lines, inline `<style>` and one inline `<script>` IIFE).
- `README.md` is a placeholder one-liner.
- There is no build step, package manager, test suite, or linter. No `package.json`.

## Running the game

- Open `index.html` directly in a browser, or serve the folder with any static server (for example `python3 -m http.server` and visit `http://localhost:8000`).
- The page is designed to work on desktop and mobile; the canvas is a fixed logical size of **480 x 720** (`BASE_W`, `BASE_H`) and is scaled to fit the viewport.

## Code layout inside `index.html`

1. **Markup** (`<div id="container">` ...): canvas `#gameCanvas`, HUD (`#hud`), boss bar, stage/combo banners, top-bar buttons (`#muteBtn`, `#motionBtn`, `#pauseBtn`), touch controls (`#touchControls`), and the start overlay (`#overlay`, `#startBtn`, difficulty buttons `.diffBtn`).
2. **Styles**: one `<style>` block using CSS for the HUD pills, overlay card, and touch controls. Reduced-motion styling hangs off `body.reduced-motion`.
3. **Script** (one IIFE, `'use strict'`). Roughly in order:
   - DOM lookups and `STORAGE_*` keys (localStorage).
   - Adaptive quality (`trackPerf`, `quality` 0–2) that reduces effects when frame time is high.
   - Config tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses).
   - Audio: a WebAudio synth (`ensureAudio`, `beep`, `noiseBurst`, the `sfx` object). Sound is generated, not loaded from files.
   - UI helpers: hearts/bombs rendering, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`, `announce` (screen-reader live region).
   - Input: keyboard (`keys` map), touch joystick, touch/mouse fire and bomb buttons, canvas mouse steering.
   - Game state and logic: `resetGame`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `fireWeapon`, `useBomb`, `addScore` / `breakChain` (kill-chain multiplier), `update(dt)`, `loseLife`, `endGame`, `togglePause`.
   - Boss attack patterns: `BOSS_PATTERNS` and the `fire*` helpers (radial, aimed spread, columns, spiral, cross, homing, double ring); `updateBoss`, `killBoss`.
   - Rendering: `drawPlane`, `drawBossShip`, `drawClouds`, `draw()`.
   - Main loop: `loop(now)` uses `requestAnimationFrame`, clamps `dt` to 0.05 s, and calls `update` then `draw` only when running and not paused.

## Game design facts (keep in sync with code)

- **Difficulties** (`easy` / `normal` / `hard`): differ in spawn rate, enemy speed, enemy shot chance, starting lives, starting bombs, and boss HP multiplier.
- **Stages**: a boss spawns once the current stage reaches `KILLS_PER_STAGE` (18) kills (`spawnBoss`, triggered from `update`). Defeating it (`killBoss`) increments `stage`. Tanks appear from stage 2. Bosses cycle through `BOSSES`.
- **Weapons**: Vulcan / Laser with 3 power levels, upgraded by power-ups.
- **Bombs**: limited smart bombs that clear the screen and damage bosses.
- **Score**: `addScore` applies a kill-chain multiplier that resets via `breakChain`.
- **Persistence**: best score, mute, difficulty, and reduced-motion preference are saved to `localStorage` under keys prefixed `skyfighter.`. Every storage access should stay tolerant of storage being unavailable.

## Controls (for reference when editing input code)

- Desktop: mouse moves the ship and click fires; Arrow keys or WASD move; Space fires; X or Shift bombs; P or Esc pauses.
- Touch: drag in the left zone to fly, tap FIRE, tap BOMB.

## Conventions and guidelines

- Keep the game as a **single self-contained HTML file** unless the user asks to split it. Do not add a bundler, framework, or npm dependency without an explicit request.
- Match the existing style: `const`/`let`, arrow functions, 2-space indentation, short helper functions inside the IIFE, and no globals.
- Preserve the logical 480 x 720 coordinate system when changing rendering or collision code.
- Any new gameplay constant should go in the relevant config table (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than being hard-coded in logic.
- Respect the reduced-motion and quality settings: new screen effects should be skipped or reduced when `reducedMotion` is on or `quality` is above 0.
- Keep touch and keyboard controls in parity when adding actions.
- Wrap `localStorage` reads and writes so the game still runs when storage is blocked.
- Accessibility: announce important state changes through `announce()` and keep the `aria-live` region working.

## Verifying changes

There is no automated test setup. To verify a change:

1. Load `index.html` in a browser and check the browser console for errors.
2. Play through at least one stage transition and one boss fight after gameplay changes.
3. Check the HUD and overlay at a phone-sized viewport as well as desktop.
4. Test mute, pause, difficulty switching, and reduced motion.

If you add tooling (tests, a linter, or a build), document the commands in this file.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-6wzzml`). Do not push to `main` without explicit permission.
- Do not open a pull request unless the user asks for one.
