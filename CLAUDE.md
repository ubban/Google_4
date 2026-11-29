# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its main content is **Sky Fighter**, a Raiden-style vertical shoot-em-up that runs in the browser on a single HTML canvas.

Files:

- `index.html` (~1,670 lines): the entire game. CSS is in a `<style>` block (~lines 10–362), markup follows, and all game logic is in one inline `<script>` IIFE (~line 422 onward).
- `README.md`: minimal project readme.

There is no build system, package manager, bundler, test suite, or linter. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000
```

No install step is required.

## Code structure (inside `index.html`)

The script is wrapped in `(function () { 'use strict'; ... })()`. Keep new code inside that wrapper; do not leak globals.

Key sections, in file order:

- **DOM references**: `const` lookups of elements by id (`gameCanvas`, `overlay`, `startBtn`, HUD elements, touch controls).
- **Config tables**: `DIFFICULTIES` (spawn rates, enemy speed, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky/cloud palettes), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (six boss definitions and `BOSS_PATTERNS` later on).
- **Persistence**: keys prefixed `skyfighter.` in `localStorage` (best score, mute, difficulty, reduced motion). All reads and writes go through these constants.
- **Audio**: a Web Audio API synth (`ensureAudio`, `beep`, `noiseBurst`). Sounds are generated, not loaded from files. Audio starts only after a user gesture via `ensureAudio()`.
- **HUD and feedback**: `renderHearts`, `renderBombs`, `flashHit`, `showComboPop`, `showStageBanner`, `screenShake`, and an `announce()` helper for screen readers (`srLive` region).
- **Input**: keyboard (`keydown`/`keyup` on `window`, keyed by `e.code`), a touch joystick (`moveZone`), and touch fire/bomb buttons. Pointer and touch handling is shared through `canvasPointFromEvent`.
- **Game state**: `resetGame()` initializes state. `update(dt)` advances the simulation. `draw()` renders each frame.
- **Weapons and enemies**: `fireWeapon`, `applyPowerUp`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, and the boss pattern functions (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`).
- **Lifecycle**: `loseLife`, `killBoss`, `endGame`, `togglePause`.
- **Main loop**: `loop(now)` computes `dt` (capped at 0.05 s), calls `update` and `draw` only when running and not paused, then calls `requestAnimationFrame(loop)`.

## Conventions

- **Plain JavaScript and CSS, ES2015+ syntax.** Match the existing style: 2-space indent, single quotes, `const`/`let`, arrow functions for callbacks.
- **Keep everything in `index.html`** unless the user asks for a split. If you do split files, keep paths relative and avoid a build step.
- **Frame-rate independence**: game-speed values should be multiplied by `dt` (seconds), not per-frame counts.
- **Accessibility and comfort**: respect the reduced-motion setting (`reducedMotion`) when adding shake, flash, or other motion effects. Announce important state changes through `announce()`.
- **Mobile**: the page is designed for phone-width viewports with touch controls. Test layout changes at narrow widths and keep `touch-action` and `passive: false` handling intact on touch controls.
- **Balance tuning** lives in the config tables at the top of the script. Prefer changing those values over hard-coding numbers in logic.

## Working in this repo

- Default branch for work is the one currently checked out; the current development branch is `claude/gifted-tesla-b95250`. Push with `git push -u origin <branch>`.
- Do not create pull requests unless the user explicitly asks.
- Commit messages should be short and imperative, and describe the gameplay or file change.
- There are no automated tests. Verify changes by loading `index.html` in a browser (a headless Chromium with Playwright works) and checking the affected behavior, including the console for errors.
- Do not commit secrets or local environment files.
