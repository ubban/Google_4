# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs entirely in the browser. The whole game is a single self-contained file, `index.html`, containing inline `<style>` and an inline `<script>` that draws everything on one `<canvas id="gameCanvas">`. There is no build step, no bundler, no package manager, and no external dependencies.

Repository contents:

- `index.html` — the complete game (markup, CSS, and JavaScript).
- `README.md` — minimal placeholder.
- `CLAUDE.md` — this file.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/index.html
```

There is currently no test suite, linter, or build command. Verify changes by playing the game in a browser (desktop and a mobile-sized viewport).

## Code architecture

All game code lives in one IIFE inside the `<script>` tag (`'use strict'`). Key sections, in file order:

- **DOM references and storage keys** — `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` persist settings in `localStorage` under the `skyfighter.*` namespace.
- **Adaptive performance** — `trackPerf` samples frame times and steps a `quality` level (0–2) up or down to keep frame rate stable.
- **Tuning data** — `DIFFICULTIES` (spawn rates, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky/cloud/sun palettes), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six bosses, cycled by stage).
- **Audio** — a Web Audio synth (`beep`, `noiseBurst`, the `sfx` table). Audio is created lazily in `ensureAudio()` after a user gesture.
- **Input** — keyboard (`keys[e.code]`), touch joystick and fire/bomb buttons, and mouse/pointer aiming on the canvas.
- **Game state** — `resetGame()` initializes the `player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, and `boss` arrays and counters.
- **Simulation** — `update(dt)` handles movement, firing, spawning, collisions, power-up pickup, and stage progression. `updateBoss(dt)` drives the boss patterns defined in `BOSS_PATTERNS`.
- **Rendering** — `draw()` renders everything, with helpers such as `drawPlane`, `drawBossShip`, and `drawClouds`.
- **Loop** — `loop(now)` runs a `requestAnimationFrame` loop; `dt` is clamped to 0.05 s so a stalled tab doesn't cause a large simulation jump.

### Game rules worth knowing

- Player starts with 3 lives (4 on Easy); lives and bombs are capped by difficulty.
- Bombs: `X`, `Shift`, or the touch bomb button. `useBomb()` clears the screen and damages bosses.
- Weapons: Vulcan and Laser, each with 3 power levels. The weapon power-up raises the level and then toggles weapon type.
- Power-ups (`life`, `bomb`, `weapon`) drop from destroyed enemies via `maybeSpawnPowerUp`.
- A stage ends after `KILLS_PER_STAGE` (18) kills, then a boss fight begins. Defeating the boss advances `stage`.
- Score uses a kill-chain multiplier that resets via `breakChain()`.
- Pause: `P` or `Escape`.
- Best score is persisted in `localStorage`.

### Conventions in the existing code

- Plain ES2015+ JavaScript, no modules, no frameworks.
- `camelCase` for functions and variables; `UPPER_SNAKE_CASE` for constants such as `DIFFICULTIES`, `BOSSES`, `KILLS_PER_STAGE`.
- Game balance lives in the data tables near the top of the script — prefer changing those over hard-coding numbers in logic.
- Accessibility hooks are present and should be preserved: the `#srLive` live region (`announce()`), a `reduced-motion` body class, and `prefers-reduced-motion` detection.
- Keep the file self-contained. Do not introduce external CDN scripts or build tooling without an explicit request.

## Making changes

- Keep edits small and localized; this is one file, so diffs are easy to review.
- After gameplay changes, test in a browser: start a run, clear a stage, fight a boss, use a bomb, pick up a power-up, pause/resume, lose all lives, and check the best-score persistence.
- Check both desktop (keyboard) and touch layouts, since the HUD and touch controls are responsive.
- Respect the `touch-action`/`user-select` settings on `html, body` — they prevent scrolling and text selection during play.

## Git

- Develop on the branch `claude/gifted-tesla-optkca`. Do not push to other branches without explicit permission.
- Do not create pull requests unless explicitly asked.
