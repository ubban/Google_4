# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single self-contained HTML5 canvas page.

Files:

- `index.html` — the entire game: markup (`<body>` HUD and overlays), CSS (`<style>`, roughly lines 10–360), and JavaScript (`<script>`, starting around line 422). There are no external dependencies, bundlers, or build steps.
- `README.md` — placeholder; contains no setup instructions.

There is no package manager, no test suite, no linter, and no CI configuration. Do not invent build or test commands. To verify changes, open `index.html` in a browser (or serve the directory with any static server) and play the game.

## Architecture of `index.html`

The script is one IIFE (`'use strict'`) with these main parts, in roughly this order:

1. **DOM references and storage keys** — elements are looked up once at the top. `localStorage` keys are prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`).
2. **Config tables** — `DIFFICULTIES` (easy/normal/hard: spawn rates, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (per-stage sky palettes, one per stage, cycling), `ENEMY_TYPES` (grunt, interceptor, tank with `minStage` gating), and `BOSSES` (six bosses, cycled by stage).
3. **Audio** — Web Audio synthesis only (`ensureAudio`, `beep`, `noiseBurst`). No audio files. Audio is created lazily on first user gesture.
4. **Input** — keyboard (arrows/WASD to move, Space to fire, X/Shift for bomb, P/Escape to pause), pointer/touch joystick on `moveZone`, and on-screen fire/bomb buttons.
5. **Sizing** — fixed logical resolution `BASE_W × BASE_H` (480×720), scaled to fit via `resize()`.
6. **Game state and logic** — `resetGame`, `update(dt)`, weapons (`fireWeapon`, `applyPowerUp`), bombs (`useBomb`), kill-chain multiplier (`addScore`, `breakChain`), enemy and boss spawning, and boss attack patterns (`BOSS_PATTERNS`, `updateBoss`, `killBoss`), plus life loss and game over (`loseLife`, `endGame`).
7. **Rendering** — `draw()` and helpers (`drawPlane`, `drawBossShip`, `drawClouds`), all on the 2D canvas.
8. **Main loop** — `loop(now)` drives `update` and `draw` each frame, and `trackPerf` adapts a `quality` level (0–2) when frame times drop.

Accessibility and UX conventions already in use — keep them working when changing related code:

- Screen-reader announcements go through `announce()` into the `srLive` live region.
- A `reduced-motion` body class (user toggle, defaulting to `prefers-reduced-motion`) suppresses screen shake, flashes, and animations.
- Mute, difficulty, and reduced-motion choices persist via `localStorage`, guarded by the existing reads/writes; keep that pattern.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split it. Do not add a build step, framework, or npm dependency for this project without asking.
- Match the existing style: 2-space indentation, single quotes in JS, `const` by default, `let` where reassigned, and small named helper functions.
- Config-driven values belong in the top-of-script tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coded in logic.
- Gameplay numbers are tuned by feel. When changing one, mention the old and new value in the commit or PR description.
- Keep the HUD and overlay layout working at phone width and with touch controls; the touch controls are shown on touch devices.
- Preserve the `'use strict'` IIFE scope — do not leak globals.

## Working in this repo

- Development branch: `claude/gifted-tesla-0yfusb`. Commit and push there; do not push to other branches without explicit permission.
- Do not open a pull request unless the user explicitly asks for one.
- Before committing, load the page in a browser and smoke-test: start a game, fire, take a bomb, pause/resume, and reach game over. Confirm no console errors.
- Keep the git history readable: one logical change per commit, with a descriptive subject line.
