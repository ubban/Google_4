# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single self-contained HTML5 canvas page.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`), and JavaScript (`<script>`) in one file (~1,670 lines). |
| `README.md` | Stub (title only). |

There is no build step, no package manager, no bundler, no test suite, and no linter configured. Do not add them unless asked.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server, e.g. `python3 -m http.server` and visit `http://localhost:8000/`. No install is needed.

## Architecture of `index.html`

The script is one IIFE (`(function () { 'use strict'; ... })();`) with no globals. Its sections, in file order:

1. **DOM refs**: `const xxxEl = document.getElementById(...)` for every HUD, overlay, and touch-control element. IDs in the markup must match these lookups exactly.
2. **Storage keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` (all `localStorage`). Renaming them will silently reset player settings.
3. **Adaptive performance**: `trackPerf` samples frame times and steps `quality` (0 full, 1 medium, 2 low) when frame time drifts.
4. **Tuning data (plain objects/arrays, the easiest place to rebalance)**:
   - `DIFFICULTIES`: spawn rate, enemy speed, shoot chance, starting lives and bombs, boss HP multiplier for `easy`, `normal`, `hard`.
   - `KILLS_PER_STAGE` (18): kills required before a stage boss is triggered.
   - `THEMES`: six sky palettes, cycled per stage.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP, unlocks at stage 2).
   - `BOSSES`: six bosses (VANGUARD → TITAN), each with colours and an `hpMul`. Bosses cycle by stage.
5. **Audio**: lazily created `AudioContext` (`ensureAudio`), with `beep` (oscillator) and `noiseBurst` (noise) primitives. Sound is muted by `muted`.
6. **HUD helpers**: `renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`, `flashHit`, `flashBomb`, `announce` (screen-reader live region).
7. **Layout**: `BASE_W = 480`, `BASE_H = 720` logical play field, scaled by `resize()`.
8. **Input**: keyboard (`keys[e.code]`), mouse on the canvas, and touch joystick plus FIRE and BOMB buttons. Touch is detected with `isTouchDevice`.
9. **Game state**: module-level `let`s (`score`, `lives`, `bombCount`, `stage`, `chain`, `multiplier`, and so on). `resetGame()` restores the defaults.
10. **Drawing**: `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()` (the full frame).
11. **Spawning and combat**: `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon` (Vulcan/Laser, 3 levels), `useBomb` (screen clear, damages bosses), `addScore` and `breakChain` (kill-chain multiplier).
12. **Boss patterns**: `BOSS_PATTERNS` is an array of bullet-pattern functions (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`). `updateBoss` picks from them.
13. **Flow**: `update(dt)` (per-frame logic and collisions), `loseLife`, `killBoss` (advances `stage`), `endGame`, `togglePause`.
14. **Main loop**: `loop(now)` clamps `dt` to 50 ms, then calls `update` and `draw` when running and not paused. `startBtn` starts a run.

### Gameplay rules worth knowing

- Stage progression: every `KILLS_PER_STAGE` kills triggers a boss after a 1.2 s delay (`bossWarned`). Defeating it increments `stage`.
- Lives and bombs come from `DIFFICULTIES[difficulty]`. Power-ups grant weapon level, bombs, or an extra life (`applyPowerUp`).
- Best score persists via `STORAGE_BEST`; the "new best" flag shows on game over.

### Controls (from the on-screen hint)

- Mouse: move to steer, click to fire. Arrows/WASD move, Space fires.
- X or Shift: bomb. P or Esc: pause.
- Mobile: drag left side to fly, tap FIRE, tap BOMB.

## Conventions

- **Keep it one file.** New game logic goes in the existing `<script>` IIFE. Do not split into modules or add external dependencies or CDNs unless the user asks.
- **Preserve the style.** Two-space indent, single quotes in JS, `const` by default, arrow functions for callbacks, and the section banner comments (`// ---------- Name ----------`).
- **Tune in the data tables first.** Prefer changing `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`, and `KILLS_PER_STAGE` over hard-coding numbers in logic.
- **Keep accessibility hooks.** Respect `reducedMotion` for new animation, and call `announce()` for important state changes.
- **Do not break the HUD IDs.** Every `getElementById` in the script needs a matching `id` in the markup.

## Verifying changes

There is no automated test suite. To check a change:

1. Load `index.html` in a browser and check the browser console for errors.
2. Play a run through at least one stage boss, using both keyboard and, if relevant, touch emulation.
3. Confirm pause (P/Esc), bomb (X/Shift), mute, difficulty switch, and that the best score persists after a reload.
4. For visual or layout changes, check both desktop and a narrow mobile viewport.

Headless Chromium with Playwright works for smoke tests if you need automation; do not commit test tooling unless asked.

## Git

- Development branch for this work: `claude/gifted-tesla-72vizm`. Commit and push there; do not push to other branches without permission.
- Do not open a pull request unless explicitly asked.
- Commit messages: short imperative subject; body explains the why for larger changes (see the history of `c4dc8f6` for the expected level of detail).
- `README.md` is a stub. Update it only if the user asks for user-facing documentation.

## Keeping this file current

Update this CLAUDE.md when the structure changes (new files, new major sections in `index.html`, renamed storage keys, changed controls, or a new build or test step). Keep it factual: describe what is in the repo now, not plans.
