# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a single-file, Raiden-style vertical shoot-em-up
played in the browser. The whole game lives in `index.html` (inline `<style>`
and one inline `<script>`, drawn on a `<canvas id="gameCanvas">`). There is no
build step, no bundler, no package manager, and no test suite.

Other files:

- `README.md`: a placeholder; not documentation of the game.
- `.git/`: the repository. Development branch is `claude/gifted-tesla-2ilznj`.

## Running and verifying

- Open `index.html` directly in a browser, or serve the folder with any static
  server (for example `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by playing
  the game in a browser. For UI or rendering changes, take a screenshot.
- Keep the file loadable without network access: no external scripts, fonts, or
  assets are currently used, and adding any would change that.

## Code layout (`index.html`)

The inline script is one IIFE (`'use strict'`). Major sections, in source order:

- **DOM references**: `const` lookups for every overlay, HUD, and touch element.
- **Storage keys**: `skyfighter.bestScore`, `skyfighter.muted`,
  `skyfighter.difficulty`, `skyfighter.reducedMotion` (all via `localStorage`).
- **Adaptive performance**: `trackPerf` samples frame time and steps a `quality`
  level (0 full, 1 medium, 2 low) that rendering uses to cut effects.
- **Tuning data**: `DIFFICULTIES` (spawn rates, enemy speed and fire chance,
  lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (sky palette
  per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses).
- **Audio**: Web Audio helpers `ensureAudio`, `beep`, `noiseBurst`, with stereo
  panning via `panFor`. Audio is created lazily on first user gesture.
- **HUD and feedback**: hearts, bombs, combo pop, stage banner, screen shake,
  hit and bomb flashes.
- **Layout and input**: `resize` scales the `BASE_W` x `BASE_H` (480 x 720)
  logical canvas to the window. Keyboard (`keys` map), mouse/pointer, and a
  touch joystick plus fire and bomb buttons.
- **Game state**: `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`,
  `maybeSpawnPowerUp`, `applyPowerUp`, `addScore` (combo multiplier),
  `breakChain`, `useBomb`, `fireWeapon`, `loseLife`, `endGame`, `togglePause`.
- **Boss patterns**: `BOSS_PATTERNS` and the `fire*` helpers
  (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`,
  `fireCross`, `fireHomingSeeded`, `fireDoubleRing`), driven by `updateBoss`.
- **Rendering**: `draw()` with helpers `drawPlane`, `drawBossShip`,
  `drawClouds`.
- **Main loop**: `loop(now)` clamps `dt` to 0.05 s, then calls `update` and
  `draw` only while running and not paused. Started with `requestAnimationFrame`.

## Controls (for reference when changing input code)

- Move: arrow keys or WASD. Fire: Space (hold) or the fire button.
- Bomb: X or Shift. Pause: P or Escape.
- Touch: left-side joystick, right-side fire and bomb buttons.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not add a
  build system or framework without being asked.
- Follow the existing style: 2-space indent, single quotes, `const`/`let`,
  arrow functions for callbacks, and section comments in the
  `// ---------- Name ----------` form.
- Gameplay numbers live in the tuning objects near the top of the script
  (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`). Prefer changing those
  over hard-coding values in logic.
- Persist user settings only through the `skyfighter.*` `localStorage` keys
  above, and keep the game working if storage is unavailable or the stored value
  is malformed.
- Respect `reducedMotion`: new screen shake, flashes, or particle effects should
  check that flag.
- Any new canvas drawing should respect `quality` so low-end devices stay smooth.
- Keep the game playable with both keyboard and touch. A new control needs a
  touch equivalent.

## Git

- Develop on `claude/gifted-tesla-2ilznj`. Push only to that branch unless the
  user says otherwise.
- Do not create pull requests unless explicitly asked.
- Commit messages: short imperative summary; end with the required attribution
  lines when committing from Claude Code.
