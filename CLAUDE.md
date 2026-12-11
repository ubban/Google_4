# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up game. It is a single-file, dependency-free HTML5 canvas app:

- `index.html` — the entire game: markup, CSS, and JavaScript in one file (~1,700 lines).
- `README.md` — placeholder; currently only a title and a stray timestamp.

There is no build step, package manager, bundler, test suite, or linter. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`). No install is needed.

## Verifying changes

There are no automated tests. After changing `index.html`:

1. Load the page in a browser and check the browser console for errors.
2. Play a few seconds on each input path you touched (keyboard, pointer/touch).
3. For gameplay changes, exercise the affected system directly (weapons, bombs, bosses, power-ups, difficulty, pause).
4. For layout changes, check both a desktop viewport and a phone-sized viewport, since the canvas scales to fit and touch controls appear on small screens.

## Code layout inside `index.html`

- **`<style>`** (top of file): dark color scheme; `#container` centers `#gameCanvas`; HUD, boss bar, combo/stage banners, touch controls, and the overlay card are absolutely positioned elements over the canvas.
- **`<body>` markup**: `#hud`, `#bossBarWrap`, `#comboPop`, `#stageBanner`, `#topBar`, `#touchControls` (`#moveZone` joystick plus `#actionZone`), `#overlay` / `#overlayCard` with `#statsRow` and `#diffRow`, and a visually hidden `#srLive` live region for screen readers.
- **`<script>`** (starts around line 422), roughly in this order:
  - Constants: `STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (one per stage, cycling), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, each with a `hpMul`).
  - Persistence: `localStorage` for best score, mute, difficulty, and reduced-motion preference.
  - Audio: Web Audio helpers (`ensureAudio`, `beep`, `noiseBurst`). Audio is created lazily on first user gesture.
  - UI helpers: hearts and bombs rendering, flashes, combo and stage banners, screen shake, difficulty switching.
  - Input and layout: `resize()` (fixed `BASE_W` × `BASE_H` = 480 × 720 logical size, scaled to fit), joystick handling, `canvasPointFromEvent`.
  - Game state: `resetGame()` builds the `player` object and clears entity arrays.
  - Rendering: `drawPlane`, `drawBossShip`, `drawClouds`, `draw()`.
  - Simulation: `update(dt)` drives movement, firing, spawning, collisions, and scoring. Boss attacks are in `BOSS_PATTERNS` (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`) with `updateBoss` and `killBoss`.
  - Flow: `loseLife`, `endGame`, `togglePause`, and `loop(now)` as the `requestAnimationFrame` driver.

## Game rules and controls (for reference when changing behavior)

- **Movement**: Arrow keys or WASD, touch joystick, or pointer drag.
- **Fire**: Hold Space, hold the on-screen fire button on touch, or press/hold the pointer on the canvas.
- **Bomb**: X or Shift clears the screen and damages bosses. Bombs are limited per run (`DIFFICULTIES[*].bombs`).
- **Pause**: P or Escape.
- **Weapons**: Vulcan and Laser. A weapon-power-up toggles between them; each has a power level.
- **Power-ups**: `life`, `bomb`, and `weapon` (see `maybeSpawnPowerUp`).
- **Stages**: each stage spawns waves until `KILLS_PER_STAGE` kills, then a boss fight. Stage backgrounds come from `THEMES`.
- **Combo**: a kill chain multiplies score; `breakChain` resets it when the player is hit or when the chain timer runs out.
- **Difficulty** (`easy` / `normal` / `hard`): changes spawn rate, enemy speed, enemy fire chance, starting lives, bombs, and boss HP multiplier.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not introduce external CDN scripts or fonts.
- Use plain JavaScript (no transpilation). Match the existing style: 2-space indent, `const`/`let`, function declarations for game functions.
- Game tuning lives in the constant tables at the top of the script (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`). Prefer changing those over hard-coding numbers in logic.
- Time-based logic uses the `dt` passed to `update(dt)`; do not tie movement to frame counts unless the existing code already does.
- Respect the reduced-motion setting (`reducedMotion`) when adding new screen shake, flashes, or particle effects.
- Keep touch support working: any new control must have a touch path as well as a keyboard path.
- Keep the page self-contained and offline-capable.

## Git

- Development branch for this session: `claude/gifted-tesla-udyvwx`. Commit and push there; do not push to other branches without permission.
- Do not open a pull request unless explicitly asked.
