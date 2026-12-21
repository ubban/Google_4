# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up played in the browser. The entire game is a single self-contained file, `index.html`, with inline CSS and one inline `<script>` that drives a `<canvas>` 2D renderer.

- `index.html` — the whole game (markup, styles, and logic).
- `README.md` — minimal placeholder; no setup or build docs.

There is no build step, package manager, bundler, test suite, or linter. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`). No dependencies need to be installed.

## Code layout (inside `index.html`)

- **`<style>`** (around lines 10–360): HUD pill styling, glassmorphic overlay card, stage banner, vignette/flash effects, mobile touch controls, and `body.reduced-motion` overrides.
- **Markup** (around lines 363–420): `#gameCanvas`, `#overlay` (title/start/game-over card), HUD elements (`#score`, `#best`, `#mult`, `#weaponName`, `#hearts`, `#bombs`, `#bossBarWrap`), touch controls (`#touchControls`, `#joystickBase`, `#fireBtn`, `#bombBtn`), and buttons (`#muteBtn`, `#motionBtn`, `#pauseBtn`, `.diffBtn`).
- **Script**: a single IIFE with `'use strict'`. Sections, in order:
  - Config constants: `DIFFICULTIES`, `KILLS_PER_STAGE` (18), `THEMES` (six stage palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled by stage), `BOSS_PATTERNS` (bullet-pattern functions).
  - Persistence keys: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`.
  - Audio: WebAudio helpers `ensureAudio`, `beep`, `noiseBurst`, and per-enemy explosion sounds.
  - Layout: `resize()` scales a fixed `BASE_W × BASE_H` (480 × 720) logical canvas to the viewport.
  - Input: keyboard (`keys` map), pointer/touch joystick, and fire/bomb buttons.
  - Simulation: `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`, `fireWeapon`, `useBomb`, `applyPowerUp`, `updateBoss`, `loseLife`, `endGame`, `togglePause`.
  - Rendering: `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`.
  - Main loop: `loop(now)` calls `trackPerf`, then `update` and `draw`, using a `dt` clamped to 50 ms.

Everything is intentionally in one file. Keep new code in that same script unless the user asks for a split.

## Gameplay reference

- **Controls**: Arrow keys or WASD to move; Space to fire (hold for continuous fire); X, Shift, or the bomb button to detonate a smart bomb; P or Escape to pause. Touch devices get a joystick, a fire button, and a bomb button.
- **Weapons**: `vulcan` (default) and `laser`. Weapon pickups raise `player.level` from 1 to 3; a pickup at level 3 switches to the other weapon and resets the level to 1. Fire cooldown is 0.15 s for vulcan and 0.1 s for laser.
- **Bombs**: a limited stock (`maxBombs`, set by difficulty), shown in the HUD. A bomb clears enemy bullets and all on-screen enemies (each worth a small score) and deals 24 damage to the boss.
- **Lives and difficulty**: `easy`, `normal` (default), and `hard` set spawn rate, enemy speed, enemy shooting chance, starting lives, starting bombs, and boss HP multiplier.
- **Stages**: every `KILLS_PER_STAGE` (18) kills advances the stage, which changes the sky theme. After a stage's kill quota is met, a boss spawns (`spawnBoss`). Bosses cycle through `BOSSES` by stage, and their HP scales with stage and difficulty.
- **Score**: base points per enemy type, multiplied by a kill-chain multiplier (`addScore`). The multiplier rises by 1 every 5 consecutive kills, up to ×10. The chain resets after about 2.2 s without a kill (`breakChain`).
- **Power-ups** (`maybeSpawnPowerUp`, `applyPowerUp`): `life`, `bomb`, and `weapon`.
- **Persistence**: the best score is saved to `localStorage` on game over, only when it is beaten. Mute, difficulty, and reduced-motion preferences are saved when changed. The current code reads and writes `localStorage` directly with no error handling, so wrap any new access in try/catch, since storage can be blocked in some browsers.

## Conventions

- Keep the game dependency-free: plain HTML, CSS, and JavaScript, with no external CDNs or libraries unless the user asks.
- Preserve the single-file structure and the existing naming style (camelCase for functions and variables, UPPER_SNAKE_CASE for config constants, `STORAGE_*` for `localStorage` keys).
- Respect `reducedMotion` and `quality` (adaptive performance level) when adding visual effects. Shakes, flashes, and particle counts should scale down with them.
- Accessibility: announce important state changes through `announce()` (which writes to the `#srLive` region), and keep the overlay and HUD readable at phone widths.
- Mobile first: the layout must work at phone width with touch controls, and must not scroll the page horizontally.
- Use the logical `BASE_W` / `BASE_H` coordinate space for all game positions and sizes; do not use raw CSS pixels in the simulation.

## Verifying changes

There are no automated tests. After changing game logic or UI:

1. Open `index.html` in a browser (or serve it locally) and check for console errors.
2. Play through start, pause/resume, weapon pickup, a bomb, losing a life, game over, and the best-score update.
3. Check the mobile layout with touch controls at phone width.
4. If you change persistence keys, confirm old saved values still load without errors.

## Git and workflow

- Default development branch for this repo: `claude/gifted-tesla-kn5he4`. Do not push to other branches without explicit permission.
- Do not open a pull request unless the user explicitly asks for one.
- Commit messages should describe the gameplay or code change in plain language.
