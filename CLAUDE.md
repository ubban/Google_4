# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A small, single-page HTML5 canvas game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. There is no build system, package manager, bundler, or test suite. Everything lives in one file:

- `index.html` (~1,670 lines): all markup, CSS (`<style>`, ~lines 10–359), and game logic (one `<script>` IIFE, ~lines 422–1667).
- `README.md`: a stub. Do not treat it as documentation.

Open `index.html` directly in a browser to run it. No server or install step is needed.

## Commands

There are none. Verify changes by loading `index.html` in a browser and playing. For automated checks, a headless Playwright run against the file works (see the environment notes for the pre-installed Chromium).

## Code layout (inside the `<script>`)

The script is wrapped in an IIFE with `'use strict'`. Top-to-bottom it is organized as:

1. **DOM refs**: `const xxxEl = document.getElementById(...)` for every HUD and overlay element.
2. **Storage keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` (all in `localStorage`).
3. **Tuning tables**: `DIFFICULTIES` (spawn rate, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses cycled by stage), and `BOSS_PATTERNS` (per-boss bullet patterns built from `fireRadial`, `fireAimedSpread`, `fireCross`, etc.).
4. **Audio**: `ensureAudio`, `beep`, `noiseBurst`, and the `sfx` table. Audio is synthesized with Web Audio; there are no sound files.
5. **HUD and effects**: hearts, bombs, combo pop, stage banner, screen shake, flash, and an adaptive `quality` level driven by `trackPerf` (frame-time based).
6. **Input**: keyboard (`keys` map), mouse (steer and click-to-fire on the canvas), and touch (virtual joystick, FIRE and BOMB buttons).
7. **Game state and loop**: `resetGame`, `update(dt)`, `draw()`, `spawnEnemy`, `spawnBoss`, `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`, and a `requestAnimationFrame` `loop(now)`. `dt` is clamped to 0.05 s.

Game state is plain module-level `let` variables inside the IIFE (`frame`, `kills`, `stage`, `stageKills`, `bossWarned`, and the entity arrays such as `enemyBullets`). Entities are plain objects with `x, y, w, h`, and collisions use `rectsOverlap`.

## Controls (as implemented)

- Keyboard: arrows or WASD to move, Space to fire, X or Shift for bomb, P or Esc to pause.
- Mouse: move to steer, click to fire.
- Touch: drag in the left zone to fly, tap FIRE, tap BOMB.

## Game rules worth knowing

- Stages advance after `KILLS_PER_STAGE` (18) kills, then a boss fight starts. The boss cycle is `BOSSES[(stage-1) % length]`.
- Tank enemies appear from stage 2 (`minStage`). Grunts and interceptors appear from stage 1.
- Weapons: Vulcan and Laser, each with 3 power levels. Power-ups include weapon level, bomb, and extra life.
- Score uses a kill-chain multiplier (`addScore`, `breakChain`).
- Difficulty (`easy`, `normal`, `hard`) changes lives, bombs, spawn pacing, and boss HP. It is persisted.
- Best score is persisted under `skyfighter.bestScore`.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not add a build step, framework, or dependencies without asking.
- Match the existing style: 2-space indent, `const` by default, single quotes, arrow callbacks, and section banner comments like `// ---------- Name ----------`.
- Keep the game's public behavior stable. Persisted localStorage keys are user data, so do not rename them without a migration.
- Respect the reduced-motion setting: effects like screen shake and flash should check `reducedMotion` before running.
- Preserve accessibility hooks: the `srLive` live region is used for announcements via `announce()`.
- Keep the touch and keyboard paths working together. A change to controls usually needs both.

## Git

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-0zwuym`). Do not push to other branches without permission.
- Commit messages in this repo are descriptive, with a short summary line and a body that explains the why.
- Do not open a pull request unless the user asks for one.
