# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up, built as a single self-contained HTML5 canvas page.

- `index.html` — the entire game: markup, CSS, and JavaScript (~1,670 lines). No build step, no bundler, no dependencies, no external scripts or stylesheets.
- `README.md` — one-line title only.

There is no `package.json`, test suite, linter, or CI configuration in the repo.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`). No install step is needed.

## Verifying changes

There is no automated test suite. Prior changes were verified with headless Playwright runs (firing, collisions, weapon pickups, boss patterns, stage advance, difficulty modes, mute/reduced-motion/pause) checking for console errors. In this environment, use the pre-installed Chromium (see environment notes) rather than installing Playwright again. When changing gameplay, exercise the affected path in a browser and confirm there are no console errors.

## Code layout (`index.html`)

| Lines (approx.) | Section |
|---|---|
| 1–9 | `<head>`: meta tags, theme color, inline SVG favicon |
| 10–359 | `<style>`: dark color scheme, HUD pills, overlay card, touch controls, top bar |
| 362–420 | Markup: `#gameCanvas`, `#hud`, boss bar, combo/stage banners, `#topBar`, `#touchControls`, `#overlay` start/game-over card |
| 422–1667 | Single inline `<script>` IIFE containing all game logic |

Within the script, the main pieces are:

- **Config constants** (~485–516): `DIFFICULTIES` (easy/normal/hard: spawn rate, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (6 stage backdrops, cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank — tank unlocks at stage 2), `BOSSES` (6 designs, cycled per stage: Vanguard, Behemoth, Specter, Dreadnought, Wraith, Titan).
- **Persistence**: `localStorage` keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`.
- **Audio** (~543–680): lazily created Web Audio context, `beep`/`noiseBurst` primitives, a `sfx` table of layered sounds, stereo panning from on-screen x. Audio is created on first user gesture.
- **Adaptive quality** (~474–483): `trackPerf` monitors frame times and steps `quality` between 0 (full), 1 (medium), 2 (low), trimming particles and shadow-blur glow.
- **Input** (~768–862): keyboard (arrows/WASD move, Space fire, X/Shift bomb, P/Esc pause), mouse (steer toward pointer, hold to fire), and touch (left-side joystick, FIRE and BOMB buttons).
- **Game state** (~864–910): `resetGame()` initializes player, bullets, enemies, boss, power-ups, score, lives, bombs, stage, and combo chain.
- **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()`.
- **Spawning**: `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp` (power-up types: `life`, `bomb`, `weapon`).
- **Weapons**: `fireWeapon()` — Vulcan (spread shot) and Laser (pierce), each with 3 power levels.
- **Update**: `update(dt)` (player, bullets, enemies, collisions, chain multiplier, stage progression), `updateBoss(dt)` (telegraphed attack patterns: `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`).
- **Flow**: `endGame()`, `togglePause()`, and `loop(now)` (requestAnimationFrame main loop, ~1640).
- **Accessibility**: `announce()` writes to the `#srLive` aria-live region; a reduced-motion toggle (`#motionBtn`) defaults to the OS `prefers-reduced-motion` setting and dampens screen shake and flash/pulse effects.

## Conventions

- Keep the game as a single self-contained file unless the user asks for a restructure. Do not add a bundler or dependencies casually.
- Use the existing constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) for tuning rather than hard-coding numbers in logic.
- Canvas base resolution is 480×720 (`BASE_W`, `BASE_H`), scaled to fit the viewport (max scale 1.6). Coordinates in game logic are in base units.
- Respect the reduced-motion setting for any new screen shake, flash, or pulse effect.
- Any new sound should go through the existing `sfx` table and the shared master gain / compressor.
- Keep the mobile layout working: the page is `overflow: hidden`, uses `touch-action: none`, and must remain usable at phone width.

## Git

- Development branch for this task: `claude/gifted-tesla-5ojy49`. Push there; do not push to `main` without explicit permission.
- Do not open pull requests unless the user asks.
