# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a single-page HTML5 canvas game, **Sky Fighter**: a Raiden-style vertical shoot-em-up.

- Everything lives in `index.html`: markup, CSS (`<style>`, ~lines 10–360), and one IIFE-wrapped `<script>` (~lines 422–end).
- No build step, bundler, package manager, or test suite. Open the file in a browser to run it.
- `README.md` is a placeholder with no project description.

## Repository layout

| Path | Purpose |
| --- | --- |
| `index.html` | The whole game |
| `README.md` | Placeholder |
| `CLAUDE.md` | This file |

## Architecture of `index.html`

**Markup.** A `#container` holds a `<canvas id="gameCanvas">`, a HUD (`#hud`: score, best, multiplier, weapon, hearts, bombs), a boss health bar (`#bossBarWrap`), combo and stage banners, top-bar buttons (mute, reduced motion, pause), touch controls (`#touchControls`: joystick zone, FIRE, BOMB), and an `#overlay` start/game-over card with difficulty buttons.

**Script.** Plain JS, `'use strict'`, inside an IIFE. Key sections, roughly in source order:

- **Persistence:** localStorage keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`.
- **Adaptive quality:** `trackPerf` samples frame times and steps `quality` (0 full, 1 medium, 2 low) when the frame rate drifts.
- **Config tables:** `DIFFICULTIES` (spawn rate, enemy speed, shot chance, lives, bombs, boss HP multiplier), `THEMES` (six sky palettes, cycled per stage), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (six bosses, cycled), `KILLS_PER_STAGE` (18).
- **Audio:** WebAudio synth via `ensureAudio`, `beep`, `noiseBurst`, and an `sfx` object. Muted state is persisted.
- **Game state:** `resetGame()` initializes `player`, arrays (`bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`), `boss`, score, chain/multiplier, and stage counters.
- **Simulation:** `update(dt)` handles input, movement, firing (`fireWeapon`), spawning (`spawnEnemy`, `spawnBoss`), collisions (`rectsOverlap`), scoring (`addScore`, kill chain via `breakChain`), bombs (`useBomb`), and power-ups (`maybeSpawnPowerUp`, `applyPowerUp`).
- **Boss attacks:** `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, seeded homing, double ring), driven by `updateBoss`. `killBoss` advances the stage.
- **Rendering:** `draw()` with helpers `drawPlane`, `drawBossShip`, `drawClouds` (parallax layers). Canvas is scaled from a fixed `BASE_W × BASE_H` = 480 × 720 logical size in `resize()`.
- **Loop:** `loop(now)` drives `update` and `draw`. `togglePause`, `loseLife` (1.5 s invulnerability), and `endGame` handle state transitions.

**Gameplay rules worth knowing:**

- Lives and bombs depend on difficulty (easy 4 lives / 3 bombs; normal and hard 3 / 2).
- Weapons: `vulcan` and `laser`, each with 3 levels. A weapon power-up raises the level; past level 3 it switches weapon type and resets to level 1.
- Power-up drops: 6% extra life, 8% bomb, 20% weapon.
- Stage progression: after `KILLS_PER_STAGE` kills, a boss spawns (warning first, then ~1.2 s delay).

**Input:** keyboard (arrows/WASD move, Space fire, X or Shift bomb, P or Esc pause), mouse (move to steer, click to fire), and touch (left-side joystick, FIRE, BOMB).

## Conventions

- Keep the game in one self-contained file unless the user asks for a split. Do not add a build step, framework, or dependencies without asking.
- Keep the code style already in use: `const`/`let`, arrow functions for callbacks, two-space indentation, single quotes.
- Gameplay tuning lives in the config tables near the top of the script (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`). Prefer changing those over hard-coding numbers in logic.
- Respect the accessibility features: `prefers-reduced-motion` and the in-game reduced-motion toggle gate screen shake, flashes, and pulses. Keep the `#srLive` announcements working for important state changes.
- Maintain both desktop and touch input paths when changing controls.

## Verifying changes

There are no automated tests or linters. To verify:

1. Open `index.html` in a browser (or serve the directory with any static server).
2. Play through at least one stage and one boss on each difficulty you touched.
3. Check the browser console for errors and confirm the HUD, boss bar, and game-over card update correctly.
4. For touch changes, test with device emulation or a touch-enabled browser.

If a headless browser is available, a short Playwright script that loads the page, clicks `#startBtn`, and checks for console errors is a reasonable smoke test.

## Git

- Development branch for this work: `claude/gifted-tesla-59xtth`. Commit and push there. Do not push to other branches without permission.
- Commit messages: imperative subject line, optional body explaining the why.
