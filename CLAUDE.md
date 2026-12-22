# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas game.

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (inline `<script>`, wrapped in an IIFE). ~1,670 lines.
- `README.md` — minimal placeholder.

There is no build step, package manager, bundler, test suite, or linter configured. Do not introduce one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests. Verify changes by running the game in a browser and playing through the affected path (title → play, weapons, bombs, stage boss, pause, game over, mobile controls if touched).
- Use `node --check` on extracted script text if you need a quick syntax check of the inline JavaScript.

## Code structure (`index.html`)

Within the inline script, the main sections are:

- **Config tables**: `DIFFICULTIES` (spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky/cloud/sun palettes), `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`.
- **Persistence keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` (localStorage). Keep these names stable so saved player data survives.
- **Audio**: Web Audio helpers (`ensureAudio`, `beep`, `noiseBurst`, `panFor`). Audio is created lazily on first user gesture; keep it that way for autoplay policies.
- **Input**: keyboard (`keys[e.code]`), mouse/pointer steering and fire, and touch joystick + FIRE/BOMB buttons.
- **Game state and loop**: `resetGame`, `update(dt)`, `draw()`, `loop(now)`. Update and draw are separate; keep game logic out of `draw`.
- **Combat**: weapons (`fireWeapon`, Vulcan/Laser with 3 power levels), bombs (`useBomb`), power-ups (`applyPowerUp`), kill-chain score multiplier (`addScore`, `breakChain`), bosses (`spawnBoss`, `updateBoss`, `killBoss`, boss bullet patterns).
- **Presentation**: HUD helpers (`renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`), `screenShake`, `flashHit`, and drawing helpers (`drawPlane`, `drawBossShip`, `drawClouds`).
- **Layout**: fixed logical resolution `BASE_W = 480`, `BASE_H = 720`, scaled to fit by `resize()`.

## Conventions

- Keep the game as a single self-contained `index.html` unless the user asks for a split. No external network dependencies, so it runs offline.
- Match the existing style: 2-space indentation, `const`/`let`, single quotes in JS, small named functions, config values in the top-level tables rather than hard-coded in logic.
- Gameplay tuning belongs in `DIFFICULTIES`, `BOSSES`, `BOSS_PATTERNS`, and `ENEMY_TYPES`. Prefer changing those over adding magic numbers.
- Respect `reducedMotion` for any new screen shake, flashing, or particle effects, and `muted` for any new sound.
- Touch support is first-class: any new control must work with both keyboard and the on-screen touch controls, and the page uses `touch-action: none`.
- The page is designed to be phone-friendly (viewport meta, `safe-area-inset` padding). Keep layouts working at small widths.

## Controls (for reference when testing)

- Keyboard: Arrows/WASD move, Space fire, X or Shift bomb, P or Esc pause.
- Mouse: move to steer, click to fire.
- Touch: drag left zone to fly, FIRE and BOMB buttons on screen.

## Git workflow

- Default work branch for this session is `claude/gifted-tesla-rz3ms7`. Commit and push there; do not push to other branches without explicit permission.
- Do not open pull requests unless the user explicitly asks.
- Write clear commit messages describing the gameplay or code change.
