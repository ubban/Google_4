# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single self-contained HTML5 canvas page.

- `index.html` — the entire game: markup, CSS, and one inline `<script>` (wrapped in an IIFE, `'use strict'`).
- `README.md` — placeholder title only.
- No build system, package manager, test suite, or linter is configured. There is nothing to install or compile.

## Running and verifying

- Open `index.html` directly in a browser, or serve the folder with any static server (e.g. `python3 -m http.server`).
- There are no automated tests. Verify changes by playing in a browser, including the mobile/touch layout when touching input or HUD code.

## Code layout inside `index.html`

The script is organized by `// ----------` section comments. Key areas, in file order:

- **DOM references and constants** (top of script): element lookups, `STORAGE_*` localStorage keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`.
- **Adaptive performance** — `trackPerf` drops the `quality` level (0 full, 1 medium, 2 low) when frame times slip.
- **Audio** — `ensureAudio`, `beep`, `noiseBurst`, and the named `sfx` set. Audio is created lazily on first user gesture.
- **HUD and feedback** — `renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`, `flashHit`, `flashBomb`, `announce` (screen-reader live region).
- **Input** — keyboard (`keys` map by `e.code`), touch joystick and fire/bomb buttons, and mouse steering on the canvas.
- **Game state** — `resetGame`, `update(dt)`, `applyPowerUp`, `fireWeapon`, `useBomb`, `addScore`/`breakChain` (kill-chain multiplier), `loseLife`, `endGame`, `togglePause`.
- **Bosses** — `spawnBoss`, `updateBoss`, `killBoss`, and `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring).
- **Rendering** — `drawPlane`, `drawBossShip`, `drawClouds`, `draw()`, and the `loop(now)` RAF driver.

## Game rules worth knowing before changing things

- Difficulty (`easy` / `normal` / `hard`) controls spawn rate, enemy fire chance, starting lives, starting bombs, and boss HP multiplier.
- Stages advance every `KILLS_PER_STAGE` (18) kills. Each stage has a boss; later stages add the `tank` enemy (`minStage: 2`).
- Weapons: Vulcan and Laser, each with 3 power levels. Bombs clear the screen and damage bosses.
- Persisted in `localStorage` under the `skyfighter.*` keys: best score, mute, difficulty, reduced motion. Keep those key names stable so players keep their saves.
- Reduced motion is honored from `prefers-reduced-motion` unless the player overrides it.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split files; the single-file, no-build design is intentional.
- Stay with vanilla JavaScript and the Canvas 2D API. Do not add frameworks or external dependencies without asking.
- Use the existing section-comment style and the `const`/`let` and arrow-function style already in the file.
- Wrap all audio and storage access so the game still works when audio is blocked or storage is unavailable.
- Keep the layout working at phone width (touch controls appear only on touch-capable devices).

## Git

- Development branch for this work: `claude/gifted-tesla-erph2s`. Push there; do not push to other branches without explicit permission.
- Do not open pull requests unless asked.
