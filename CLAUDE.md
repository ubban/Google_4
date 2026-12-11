# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs entirely in the browser as a single HTML5 canvas page.

- `index.html` — the whole game: markup, CSS (`<style>`, ~lines 10–362), canvas element, and one inline `<script>` IIFE (~lines 422–end) containing all game logic, rendering, audio, and input.
- `README.md` — minimal placeholder; no setup instructions.

There is no package manager, build step, bundler, test suite, linter, or CI configuration. Do not add tooling unless asked.

## Running the game

Open `index.html` directly in a browser (double-click or `file://`), or serve the directory with any static server, e.g. `python3 -m http.server` and visit `http://localhost:8000`. No install step is needed.

## Architecture (inside the script IIFE)

Everything lives in one closure; there are no modules or globals to export.

- **Config tables**: `DIFFICULTIES` (easy/normal/hard: spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six stage sky palettes, cycled per stage), `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`.
- **Game state**: reset in `resetGame()`. Core state covers player, enemies, bullets, power-ups, explosions, score, combo chain, stage, lives, and bombs.
- **Main loop**: `loop(now)` → `update(dt)` for simulation → `draw()` for rendering. Time step `dt` is passed through, so keep physics frame-rate independent.
- **Weapons and power-ups**: `fireWeapon()` (Vulcan/Laser, 3 levels each), `applyPowerUp()`, `maybeSpawnPowerUp()`.
- **Bosses**: `spawnBoss()`, `updateBoss()`, `killBoss()`, with attack patterns in `BOSS_PATTERNS` (`fireRadial`, `fireAimedSpread`, `fireCross`, etc.).
- **Rendering**: canvas 2D drawing helpers (`drawPlane`, `drawBossShip`, `drawClouds`) plus DOM HUD updates (`renderHearts`, `renderBombs`, banners, combo pops).
- **Audio**: Web Audio synthesis only (`beep`, `noiseBurst`, `ensureAudio`); no audio asset files. Audio starts lazily on user gesture.
- **Input**: keyboard (`keys[e.code]`), touch joystick (`joystickStart/Move/End`), and pointer via `canvasPointFromEvent`. Canvas is scaled from a fixed `BASE_W × BASE_H` (480 × 720) in `resize()`.
- **Persistence**: `localStorage` keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. All reads are unguarded today; keep it that way unless you are asked to harden it.

## Controls (for testing)

- Move: arrow keys or WASD; mouse-steer on desktop; drag-left joystick on mobile.
- Fire: hold `Space` (or hold the mouse button / tap FIRE on mobile). Fire is a held state, read each frame in `update()`.
- Smart bomb: `X` or either Shift (tap FIRE/BOMB on mobile).
- Pause: `P` or `Escape`.

## Conventions

- Keep the game as a single self-contained `index.html` unless the user asks for a split. No external network dependencies; the favicon is an inline SVG data URI.
- Match the existing style: 2-space indent, `const`/`let`, camelCase function names, UPPER_SNAKE constants, and comments only where logic is non-obvious.
- Preserve the mobile and reduced-motion paths when changing visuals or input. Visual effects such as `screenShake` and `flashHit` should respect `reducedMotion`.
- Keep the 480 × 720 logical resolution as the basis for gameplay coordinates.

## Verifying changes

No automated checks exist. After a change, open the page in a browser and exercise the affected path manually (start a run, fire, use a bomb, reach a boss, pause, change difficulty, and check mobile layout by resizing). For a headless check, Playwright with the pre-installed Chromium can load the page and capture console errors.

## Git

- Work on the branch the session specifies; do not push to other branches without permission.
- Commit messages should describe the gameplay or code change in the imperative mood.
