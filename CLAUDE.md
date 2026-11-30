# CLAUDE.md

Guidance for working in this repository.

## Overview

This repo is a single-file browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up built as one HTML5 canvas page.

- `index.html` (~1,670 lines) contains all markup, CSS (`<style>`, starts ~line 10) and game logic (`<script>`, starts ~line 422).
- `README.md` is a stub.
- There is no build step, package manager, test suite, or linter. Nothing needs to be installed.

## Running it

Open `index.html` directly in a browser, or serve the folder with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

Verify changes by playing them in a browser, not only by reading the code. Check at least the desktop and a narrow/touch viewport, since the layout and touch controls adapt to both.

## Code structure (inside `index.html`)

The script is one IIFE (`(function () { 'use strict'; ... })()`). Keep new code inside it; do not add globals.

Major sections, in file order:

1. **DOM references** (`const canvas = …`, `hudEls`, overlay and button elements).
2. **Storage keys** — `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. All reads go through `localStorage`; keep the key names stable so saved player data survives.
3. **Adaptive performance** — `trackPerf()` lowers a `quality` level (0 full, 1 medium, 2 low) when frame time is high.
4. **Config tables** — `DIFFICULTIES` (spawn rates, enemy speed/fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six stage palettes, cycled by stage), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (six bosses, cycled by stage).
5. **Audio** — `ensureAudio()`, `beep()`, `noiseBurst()` and an `sfx` object built on the Web Audio API. Audio is created lazily after the first user gesture. Respect `muted`.
6. **Input** — keyboard (`keys[e.code]`), mouse (`mouseActive`, click-to-fire), and touch (a joystick in `moveZone`, plus `fireBtn` and `bombBtn`). `P`/`Esc` pause, `X`/`Shift` bomb, `Space` fire.
7. **Game state and loop** — `resetGame()`, `update(dt)`, and the render functions (`drawPlane`, `drawBossShip`, and others). `update` is the per-frame simulation; drawing happens separately.
8. **Weapons and bosses** — `fireWeapon()` (Vulcan/Laser, 3 levels each), `useBomb()`, `BOSS_PATTERNS` (radial, spread, spiral, cross, homing, and similar), `updateBoss()`, `killBoss()`.
9. **Power-ups** — `maybeSpawnPowerUp()` and `applyPowerUp()` handle `life`, `bomb`, and `weapon` types.

### Game flow

- Score is `addScore()`, multiplied by the kill-chain combo (`breakChain()` resets it).
- Every `KILLS_PER_STAGE` kills, the boss warning fires and `spawnBoss()` runs. Defeating the boss advances the stage (`killBoss()`) and shows a stage banner.
- Taking a hit reduces `lives` and shows the hit flash and screen shake. At zero lives, `endGame()` runs and saves the best score if it is beaten.
- Pause is handled by `togglePause()`. Updates are skipped while `paused` or `gameOver`.

## Conventions

- **Single file.** Put new CSS, markup, and JS in `index.html` unless the user asks for a split. Do not introduce a bundler, framework, or npm dependency without asking.
- **Vanilla JS, ES2017+ style** — `const`/`let`, arrow functions, and template strings already appear throughout.
- **Tune gameplay through the config tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding magic numbers in the update loop.
- **Keep the game loop allocation-light.** Frame-rate matters here: the adaptive quality system exists for it. Reuse arrays and objects where practical, and gate expensive effects on `quality`.
- **Accessibility:** honor `reducedMotion` for screen shake and flashes, keep `srLive` announcements for important state changes, and keep the keyboard controls working.
- **Mobile:** keep touch targets usable and `touch-action: none` on the canvas and controls. Test layout changes at phone width with a 16px side gutter and no horizontal scroll.
- Preserve the existing comment-section style (`// ---------- Section ----------`) when adding a new section.

## Git

- Develop on the branch assigned to the session (currently `claude/gifted-tesla-el7ps0`). Do not push to other branches without permission.
- Do not open a pull request unless the user asks for one.
- Commit messages: a short imperative summary line, then a body that explains the why when it isn't obvious.
