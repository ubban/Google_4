# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a single-page HTML5 canvas game.

- `index.html`: the entire game (markup, CSS, and JavaScript in one file, about 1,670 lines).
- `README.md`: minimal placeholder (title only).

There is no build step, no package manager, no dependencies, and no test suite. The game runs by opening `index.html` in a browser.

## Running and verifying

- Run: open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- Tests: none exist. Verify changes by playing the game in a browser, and check the browser console for errors.
- Lint/build: none configured. Do not introduce tooling unless asked.

## Code layout inside `index.html`

- `<style>` (around lines 10–360): all CSS. HUD is a pill-style row at the top (`#hud`), with overlays for the title/game-over card (`#overlay`), boss health bar (`#bossBarWrap`), combo popup (`#comboPop`), stage banner (`#stageBanner`), and hit/bomb flashes (`#flash`, `#vignette`).
- `<body>` (around line 361): DOM structure. Touch controls (`#touchControls`: joystick, FIRE, BOMB) are shown on mobile.
- `<script>` (around line 422 onward): one IIFE with `'use strict'`. Sections, in order:
  - DOM lookups and `STORAGE_*` keys.
  - Adaptive performance (`trackPerf`, `quality` 0–2) that lowers effects quality when frame times slip.
  - Tuning tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (background palettes cycled by stage), `ENEMY_TYPES`, `BOSSES`.
  - Audio (`ensureAudio`, `beep`, `noiseBurst`), rendering helpers, and input (keyboard, mouse, touch joystick).
  - Game state and logic: `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`, `fireWeapon`, `useBomb`, `applyPowerUp`, `updateBoss`, `BOSS_PATTERNS`, `killBoss`, `loseLife`, `endGame`, `togglePause`.
  - Rendering: `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`.
  - Main loop: `loop(now)` with `requestAnimationFrame`.

Game state is module-level `let` variables inside the IIFE (for example `score`, `stage`, `kills`, `quality`). Keep new state inside that scope; do not leak globals.

## Controls (keep these in sync with `#controlsHint`)

- Mouse: move to steer, click to fire.
- Keyboard: Arrows or WASD to move; Space to fire; X or Shift for bomb; P or Esc to pause.
- Touch: drag left side to fly, tap FIRE, tap BOMB.

## Game rules worth knowing

- Difficulty (`easy` / `normal` / `hard`) sets spawn rate, enemy speed, enemy fire chance, starting lives, starting bombs, and boss HP multiplier.
- Each stage is `KILLS_PER_STAGE` (18) kills, then a boss fight. Defeating a boss advances `stage` and switches the background theme.
- Tanks appear from stage 2; grunts and interceptors from stage 1.
- Score uses a kill-chain multiplier (`addScore`, `breakChain`).
- Weapons: Vulcan and Laser, each with power levels. Power-ups include weapon level, bomb, and extra life.

## Persistence

All saved state uses `localStorage` with the `skyfighter.` prefix:

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

If you rename or add a key, keep existing users' saved values working (or document the migration).

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not add a build system, framework, or external dependency without asking.
- Match the existing style: 2-space indentation, single quotes in JS, `const` by default, section comments with `// ---------- Name ----------`.
- Keep game tuning in the constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`) rather than hard-coding numbers in logic.
- Accessibility: status changes are announced through the `#srLive` live region via `announce()`. Respect `reducedMotion` for new animations and screen shake.
- Mobile: the canvas uses `touch-action: none`. Keep touch and pointer handling working when changing input code.
- Keep the `<meta name="description">` and `<title>` in sync with the game's name.

## Git workflow

- Develop on the branch specified by the session (currently `claude/gifted-tesla-pmxw5u`). Do not push to other branches without permission.
- Do not open a pull request unless the user asks.
- Commit messages: imperative subject line, with a body that explains the why for non-trivial changes.
