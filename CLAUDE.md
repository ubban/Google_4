# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a small, dependency-free browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. The entire game lives in one file, `index.html` (about 1,670 lines: inline CSS, markup, and one IIFE-wrapped `<script>`). `README.md` is a stub.

There is no build step, package manager, test suite, or linter. Do not add one unless asked.

## Running the game

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- Verify changes by playing them in a browser. There are no automated tests to run.

## Code layout (`index.html`)

- **CSS** (`<style>`, about lines 10–362): HUD pills, hearts and bomb indicators, glassmorphic overlay card, combo and stage banners, and the low-health vignette.
- **Markup** (after `<style>`): a single `<canvas id="gameCanvas">` plus overlays, HUD elements, difficulty buttons, and touch controls (`moveZone`, `fireBtn`, `bombBtn`).
- **Script** (`<script>`, about lines 422–1668): one IIFE. The main parts, in order:
  - Constants: `STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`.
  - Audio: `ensureAudio`, `beep`, `noiseBurst`, and the `sfx` object. Audio is created lazily on the first user gesture.
  - Input: keyboard (`keys`), touch joystick, fire and bomb buttons, and mouse on the canvas.
  - Game state and flow: `resetGame`, `update(dt)`, `loseLife`, `endGame`, `togglePause`.
  - Combat: `fireWeapon`, `useBomb`, `spawnEnemy`, `spawnBoss`, `updateBoss`, `killBoss`, the boss bullet-pattern helpers (`fireRadial`, `fireSpiralBurst`, `fireHomingSeeded`, and others), `applyPowerUp`.
  - Rendering: `draw()` and its helpers (`drawPlane`, `drawBossShip`, `drawClouds`). `loop(now)` is the `requestAnimationFrame` driver.

## Game rules worth knowing

- **Controls:** Arrow keys or WASD to move, Space to fire, `X` or Shift to bomb, `P` or Escape to pause. Mouse steers and clicks to fire. Touch uses a left-side drag joystick plus FIRE and BOMB buttons.
- **Difficulty** (`DIFFICULTIES`): `easy`, `normal`, and `hard` set spawn rate, enemy speed, enemy fire chance, starting lives, bombs, and boss HP multiplier.
- **Stages:** every `KILLS_PER_STAGE` (18) kills advances the stage. Each stage's wave ends in a boss, which has multiple attack patterns and a health bar.
- **Scoring:** a kill-chain multiplier (`addScore`, `breakChain`) rewards consecutive kills.
- **Power-ups** (`applyPowerUp`): `life`, `bomb`, and `weapon`. Weapons are Vulcan or Laser, each with 3 power levels.

## Persistence

The game stores these keys in `localStorage`. Every access should be wrapped so the game still works when storage is unavailable (private mode, blocked storage):

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

## Conventions

- Keep the game in a single self-contained HTML file with no external dependencies, unless the user asks otherwise.
- Keep the existing structure: state in closure variables inside the IIFE, constants in UPPER_CASE, and `loop(now)` calling `update(dt)` then `draw()`. `dt` is clamped to 0.05 s, so keep per-frame logic correct for variable frame times.
- When tuning gameplay, change the values in `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, or `BOSS_PATTERNS` rather than hard-coding numbers in the logic.
- Respect the reduced-motion setting when adding screen effects (`screenShake`, flashes, particles). It defaults to the OS `prefers-reduced-motion` value and can be overridden by the saved preference.
- Keep touch controls working when changing input handling. The game targets both desktop and mobile.

## Git

- Develop on the branch assigned for the session. Do not push to other branches without permission.
- Commit only when asked, or when the task calls for it.
