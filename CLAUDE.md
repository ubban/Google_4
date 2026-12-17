# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single self-contained HTML5 canvas page.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS, and JavaScript (~1,670 lines, no build step, no external dependencies). |
| `README.md` | Placeholder. Contains only the title and a stray timestamp. |

There is no package manager, test suite, bundler, or CI configuration in the repo.

## Running and testing

- **Run:** open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server` and visit `http://localhost:8000`).
- **Build / lint / test:** none exist. Verify changes by loading the page in a browser and playing through the affected behavior. Check the browser console for errors.
- Keep it dependency-free. Do not add a build step or external libraries unless the user asks for one.

## Architecture of `index.html`

The file is organized top to bottom as:

1. **`<style>`** (about lines 10–361): layout, HUD pills, overlay card, touch controls, themes, and reduced-motion rules. Responsive scaling is done with `resize()`.
2. **Markup** (about lines 362–421): the `#container` with a `<canvas id="gameCanvas">`, the HUD (`#score`, `#best`, `#mult`, `#weaponName`, `#weaponLvl`, `#hearts`, `#bombs`), boss bar, stage banner, top-bar buttons (`#muteBtn`, `#motionBtn`, `#pauseBtn`), touch controls, and the start/title overlay (`#overlay`, `#startBtn`, difficulty buttons `.diffBtn`).
3. **One IIFE `<script>`** (about lines 422–1668) wrapping all logic in `(function () { 'use strict'; ... })()`. Nothing is exposed on `window`.

### Key sections in the script

| Area | Notes |
| --- | --- |
| Storage keys | `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Persisted via `localStorage`. |
| `DIFFICULTIES` | `easy` / `normal` / `hard`. Each sets spawn timing, enemy speed, enemy fire chance, starting lives and bombs, and a boss HP multiplier. |
| `THEMES` | Six sky palettes that rotate as the stage advances. |
| `ENEMY_TYPES` | `grunt`, `interceptor` (weaving), and `tank` (4 HP, unlocks at stage 2). |
| `BOSSES` | Six boss designs with an HP multiplier each. Bosses use patterns from `BOSS_PATTERNS`. |
| `KILLS_PER_STAGE` | 18. Reaching this many kills in a stage triggers a boss spawn (see the `spawnBoss()` call in `update()`). |
| Weapons | `vulcan` (spread shots, up to 3 levels) and `laser` (piercing, up to 3 levels). Collecting a weapon pickup at max level toggles the weapon type and resets the level to 1. |
| Power-ups | `life`, `bomb`, and `weapon`, spawned by `maybeSpawnPowerUp()` with fixed probabilities. Applied in `applyPowerUp()`. |
| Audio | Procedural Web Audio in the `sfx` object, using `beep()` and `noiseBurst()`. Created lazily by `ensureAudio()`, which runs on the first user gesture. |
| Adaptive quality | `trackPerf()` steps a `quality` level (0–2) up or down based on the average frame time over 45 frames. |
| Game loop | `update(dt)` for simulation, `draw()` for rendering, and `loop(now)` driving them through `requestAnimationFrame`. |
| Game over / pause | `endGame()` writes the best score. `togglePause()` is shared by the pause button and the `P`/`Esc` keys. |
| Accessibility | `announce()` writes to the `#srLive` live region. Reduced motion (`body.reduced-motion`) disables shake, flash, and pulse. The initial value comes from `prefers-reduced-motion` unless the user has set it. |

### Controls

- **Keyboard:** arrows or WASD to move, Space to fire, X or Shift to bomb, P or Esc to pause.
- **Mouse:** move to steer, hold click to fire.
- **Touch:** drag the left zone to fly, tap FIRE, tap BOMB. Touch controls are shown when `'ontouchstart' in window` or `navigator.maxTouchPoints > 0`.

## Conventions

- **Coordinate space:** the game logic uses a fixed `BASE_W × BASE_H` (480 × 720) canvas, scaled by `resize()`. Write gameplay code in these base units, not in CSS pixels.
- **Time:** `update(dt)` takes seconds. Speeds are in pixels per second. Keep new timers frame-rate independent.
- **Style:** two-space indentation, single quotes, `const` by default, and `let` only when a value is reassigned. Keep the existing section comments (`// ---------- Name ----------`).
- **Tuning:** gameplay numbers live in the constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) and in the spawn functions. Prefer adding to those tables over hard-coding values.
- **Persistence:** namespace any new `localStorage` key with `skyfighter.` and wrap access in a safe read, since storage may be unavailable.
- **Audio:** sounds should only start after `ensureAudio()` has run, so browser autoplay policies are respected.
- **Accessibility:** new visual effects that shake or flash must respect `reducedMotion`. New status messages should go through `announce()`.

## Git and branches

- Development branch for this work: `claude/gifted-tesla-gnc0l2`.
- Commit history so far: `Initial commit`, then `Add Sky Fighter: Raiden-style vertical shoot-em-up game`.
- Do not open a pull request unless the user asks for one.

## Maintaining this file

Update this CLAUDE.md when the structure changes in a way that would mislead a future reader. Examples include adding a second file, adding a build or test step, or changing the tuning tables or controls. Keep it factual and based on the code, and avoid recording temporary state.
