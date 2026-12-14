# CLAUDE.md

Guidance for working in this repository.

## What this is

`Google_4` contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a single-page HTML5 canvas game. There is no build system, no package manager, and no test suite.

## Repository layout

| Path | Purpose |
| --- | --- |
| `index.html` | The entire game: markup (`<body>`), inline CSS (`<style>`, ~lines 10–362), and inline JavaScript (`<script>`, ~line 422 to end). |
| `README.md` | Minimal project readme. |
| `CLAUDE.md` | This file. |

## Running the game

Open `index.html` directly in a browser. No server, install step, or bundler is needed.

## Code structure (inside `index.html`)

The script is one IIFE (`(function () { 'use strict'; ... })();`). Everything is closure-scoped; nothing is exported to `window`.

- **DOM references** are grabbed once at the top of the script by `id` (`gameCanvas`, `overlay`, `startBtn`, `hearts`, `bombs`, `touchControls`, `bossBarWrap`, etc.). If you add a new HUD element, add its `id` in the markup and fetch it here.
- **Tuning tables** sit together near the top of the script:
  - `DIFFICULTIES`: spawn timing, enemy speed and fire chance, starting lives and bombs, and boss HP multiplier for `easy`, `normal`, and `hard`.
  - `KILLS_PER_STAGE` (18): kills needed before a boss warning and boss spawn.
  - `THEMES`: sky gradient, cloud, and sun colors, cycled per stage.
  - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), and `tank` (multi-hit), with size, HP, speed, color, score, and the earliest stage each appears.
  - `BOSSES`: six boss designs (name, palette, `hpMul`). The boss is chosen by stage.
  - `BOSS_PATTERNS`: attack patterns used by `updateBoss`.
- **Game state** is plain module-level `let` variables (`lives`, `bombCount`, `stage`, `kills`, `score`, `player`, arrays such as `enemies`, `bullets`, `powerUps`, and so on). `resetGame()` reinitializes all of them; keep it in sync when you add state.
- **Main loop**: `loop(now)` calls `trackPerf`, then `update(dt)`, then `draw()` while `running && !paused`. `dt` is clamped to 50 ms. `update` handles movement, spawning, collisions, and boss logic. `draw` renders everything, including the parallax clouds (`drawClouds`), planes (`drawPlane`), and bosses (`drawBossShip`).
- **Adaptive quality**: `trackPerf` watches a 45-frame rolling average and steps `quality` (0 full, 1 medium, 2 low) down when frames are slow and back up when they are fast.
- **Audio**: a lazily created `AudioContext` (`ensureAudio`) backs a small `sfx` object built from `beep` and `noiseBurst`. Audio starts only after a user gesture.
- **Input**: keyboard (`keys` map on `e.code`), mouse on the canvas, and touch (`joystick*` helpers plus fire and bomb buttons). The touch controls are shown only on touch-capable devices.

## Controls

- Mouse: move to steer, click to fire.
- Keyboard: arrows or WASD to move, Space to fire, X or Shift for a bomb, P or Esc to pause.
- Touch: drag in the left zone to fly, tap FIRE, tap BOMB.

## Gameplay systems

- **Weapons**: `vulcan` and `laser`, each with 3 power levels. The weapon power-up raises the level, and at level 3 it switches weapon type.
- **Power-ups** (`applyPowerUp`): `life`, `bomb`, `weapon`. They are dropped by `maybeSpawnPowerUp`.
- **Bombs**: limited per difficulty. A bomb clears the screen and damages bosses (`useBomb`).
- **Scoring**: a kill-chain multiplier (`addScore`, `breakChain`).
- **Stages**: after `KILLS_PER_STAGE` kills, a warning shows, then a boss spawns. Defeating the boss (`killBoss`) advances `stage` and changes the theme.
- **Game over**: `loseLife` decrements lives, and `endGame` shows the overlay with score, best score, and stage.

## Persistence

Settings and scores are stored in `localStorage` under these keys:

| Key | Value |
| --- | --- |
| `skyfighter.bestScore` | Best score as a number string. |
| `skyfighter.muted` | `'1'` when muted. |
| `skyfighter.difficulty` | `easy`, `normal`, or `hard`. Defaults to `normal`. |
| `skyfighter.reducedMotion` | `'1'` or `'0'`. If unset, it follows `prefers-reduced-motion`. |

Storage calls are not wrapped in try/catch. If you change persistence, account for private-mode or blocked-storage failures.

## Conventions

- Keep the game in one file unless there is a clear reason to split it. Everything currently assumes a single `index.html`.
- Use `const` and `let`, and keep the `'use strict'` IIFE wrapper.
- Keep tuning values in the tables at the top of the script, not inline in update or draw code.
- Respect the reduced-motion setting for new screen effects. `screenShake` scales its magnitude down and caps its duration, and `flashHit` and `flashBomb` skip entirely, when `reducedMotion` is true.
- Keep the HUD accessible: `announce()` feeds the screen-reader live region (`srLive`).
- Base canvas size is 480×720. `resize()` scales it to fit the window. Layout and hit-box values assume this size.

## Testing and verification

There is no automated test suite or linter. Verify changes by opening `index.html` in a browser and playing through the affected path:

1. Start a game on each difficulty you touched.
2. Check the desktop controls and, if relevant, the touch controls.
3. Reach a boss (about 18 kills) if you changed stage, boss, or scoring logic.
4. Confirm that the best score, mute, difficulty, and reduced-motion settings persist across reloads.

## Git

- Development branch for automated work: `claude/gifted-tesla-eub905`.
- Commit messages should be short and imperative, following the existing history (for example, "Add Sky Fighter: ...").
