# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser on an HTML canvas.

- `index.html` — the entire game: markup, CSS, and JavaScript in one self-contained file (~1,670 lines). No build step, no dependencies, no network calls.
- `README.md` — minimal project title stub.

There is no package manager, test suite, linter, or CI configured.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, e.g. `python3 -m http.server` and visit `http://localhost:8000`.

## Code layout inside `index.html`

- **`<style>`** (≈ lines 10–360): all styling, including the HUD, overlay card, touch controls, and a `.reduced-motion` body class.
- **`<body>`** (≈ lines 361–420): the DOM skeleton. Key element IDs: `gameCanvas`, `hud` (`score`, `best`, `mult`, `weaponName`, `weaponLvl`, `hearts`, `bombs`), `bossBarWrap`, `overlay` (`startBtn`, `diffRow`, `statsRow`), `touchControls` (`moveZone`, `fireBtn`, `bombBtn`), and `topBar` (`muteBtn`, `motionBtn`, `pauseBtn`).
- **`<script>`** (≈ lines 422–1668): one IIFE (`'use strict'`) containing all game logic. Major sections, in file order:
  - **Config tables:** `DIFFICULTIES` (easy/normal/hard), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six boss designs), `BOSS_PATTERNS` (bullet patterns).
  - **Persistence:** `localStorage` keys prefixed `skyfighter.` — `bestScore`, `muted`, `difficulty`, `reducedMotion`.
  - **Audio:** `ensureAudio`, `beep`, `noiseBurst`, and a named `sfx` set. Audio is generated with the Web Audio API; no audio files.
  - **Input:** keyboard (`keys` map), mouse steering on the canvas, and a touch joystick plus FIRE/BOMB buttons.
  - **Game state and loop:** `resetGame`, `update(dt)`, `draw()`, and `loop(now)` driven by `requestAnimationFrame`. `dt` is clamped to 50 ms.
  - **Gameplay:** `spawnEnemy`, `spawnBoss`, `updateBoss`, `killBoss`, `applyPowerUp`, `fireWeapon`, `useBomb`, `addScore` (with combo multiplier via `breakChain`), `loseLife`, `endGame`, `togglePause`.
  - **Rendering:** `drawPlane`, `drawBossShip`, `drawClouds`, plus HUD helpers `renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`.
  - **Adaptive quality:** `trackPerf` lowers `quality` (0 full → 2 low) when frame time is high and raises it again when frames are fast.

## Conventions

- **Keep it a single file.** The project is deliberately dependency-free. Do not add a build system, bundler, framework, or external CDN script unless the user asks for it.
- **Keep the IIFE and `'use strict'`.** Game state lives inside the closure; don't leak new globals onto `window`.
- **Use the existing config tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) when adding content, rather than hard-coding numbers in logic.
- **Persist settings only through the `skyfighter.*` keys**, and wrap any new storage access so it doesn't break when storage is unavailable.
- **Preserve accessibility hooks:** the `srLive` live region (via `announce()`), `aria-*` attributes on controls, and the reduced-motion path (`reducedMotion` gates screen shake, flashes, and pulses).
- **Preserve mobile support.** The layout scales to `BASE_W × BASE_H` (480 × 720) via `resize()`. Touch and mouse controls must both keep working.
- **Match the existing style:** 2-space indentation, single quotes in JS, short section comments of the form `// ---------- Name ----------`.

## Verifying changes

There are no automated tests. To verify a change:

1. Open `index.html` in a browser (or use the pre-installed Playwright/Chromium headlessly) and start a game.
2. Exercise the affected path on each difficulty if the change touches balance.
3. Check the browser console for errors.
4. For UI changes, check both the desktop layout and a phone-sized viewport, and test the touch controls if relevant.
5. If you change audio, rendering, or input, confirm the change in the running game, not only by reading the code.

## Git workflow

- Develop on the branch the session specifies (currently `claude/gifted-tesla-q90txb`). Do not push to other branches without permission.
- Commit only when asked or when a task is complete. Write clear, imperative commit messages describing the change.
- Do not open a pull request unless the user explicitly asks for one.
