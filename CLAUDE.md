# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The whole game is a single static file, `index.html` (CSS in a `<style>` block, JavaScript in one `<script>` block, drawn on a `<canvas id="gameCanvas">`). `README.md` is a one-line stub.

There is no build step, no package manager, no bundler, and no test suite. To run the game, open `index.html` in a browser (or serve the directory with any static server).

## Repository layout

- `index.html` — the entire game (~1,670 lines).
- `README.md` — minimal project title.
- `CLAUDE.md` — this file.

## Code map (`index.html`)

All game code lives in one IIFE inside the `<script>` block. Useful landmarks:

- **Config tables** (top of script): `DIFFICULTIES` (easy/normal/hard: spawn rate, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six sky palettes, cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six boss designs, indexed by `(stage - 1) % 6`).
- **Persistence**: `localStorage` keys prefixed `skyfighter.` — best score, mute, difficulty, reduced motion.
- **Audio**: Web Audio API synthesis only (`beep`, `noiseBurst`, and the `sfx` table). No audio files. Audio context is created lazily by `ensureAudio()` on first user gesture.
- **Input**: keyboard (`keydown`/`keyup` on `window`; arrows/WASD to move, Space or hold to fire, X/Shift for bomb, P/Escape to pause), touch joystick and fire/bomb buttons, and mouse (canvas move + mousedown fire).
- **Game state**: module-level `let`s around line 864 (`player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, `boss`, score/lives/bombs/stage/chain/multiplier).
- **Core loop**: `loop(now)` → `update(dt)` → `draw()`. `dt` is clamped to 50 ms. Boss attack patterns are the `fire*` helpers (`fireRadial`, `fireAimedSpread`, `fireCross`, `fireHomingSeeded`, etc.), driven by `updateBoss(dt)`.
- **Progression**: after `KILLS_PER_STAGE` kills a boss spawns (`spawnBoss`); defeating it advances the stage (`endGame` handles game over). Power-ups (`life`, `bomb`, `weapon`) drop from enemies. Weapons are `vulcan` and `laser`, each with levels 1–3.
- **Adaptive quality**: `trackPerf` lowers `quality` (0 full, 1 medium, 2 low) when frame time is poor, reducing shadows, glow, and particle counts.
- **Rendering**: everything is drawn with 2D canvas primitives (`drawPlane`, `drawBossShip`, `drawClouds`); `resize()` scales the 480×720 base canvas to fit the window (max scale 1.6). HUD elements are plain DOM nodes updated by `render*`/`update*` helpers.
- **Accessibility**: `announce()` writes to the `srLive` live region; reduced-motion mode is honoured from the OS preference and a toggle button.

## Conventions

- Keep the game self-contained in `index.html`. Do not add a build system, framework, or external CDN dependency unless the user asks for it.
- Preserve the existing style: 2-space indentation, single quotes in JS, `const`/`let`, and small named helper functions.
- Use the existing `beep`/`noiseBurst`/`sfx` helpers for any new sound rather than adding audio assets.
- Use the `localStorage` key prefix `skyfighter.` for any new persisted setting.
- Any new visual effect should respect `quality` and `reducedMotion` so low-end devices and motion-sensitive users are not penalised.
- New UI text should be reachable by screen readers (update `srLive` via `announce()` for significant state changes).

## Testing and verification

There are no automated tests or linters configured. Verify changes by:

1. Opening `index.html` in a browser and playing through at least one stage and one boss fight.
2. Checking the browser console for errors.
3. Testing both keyboard and touch controls when touching input code.
4. Testing all three difficulties when touching balance values.

A headless Chromium with Playwright is usually available in the cloud environment and is a good way to smoke-test the page.

## Git workflow

- Default working branch for automated sessions: `claude/gifted-tesla-fz0xjv`.
- Commit with clear, imperative messages describing the gameplay or code change.
- Do not open pull requests unless the user asks for one.
