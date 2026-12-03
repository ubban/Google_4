# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game lives in a single file, `index.html`, containing inline CSS, markup, and JavaScript. There is no build step, no package manager, and no external assets — audio is synthesized with the WebAudio API.

Files:
- `index.html` — the whole game (≈1,670 lines).
- `README.md` — minimal project title.
- `CLAUDE.md` — this file.

## Running and testing

- No build or install is required. Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`) and load it from `localhost`.
- There is no test suite or linter configured. Verify changes by playing the game in a browser (or with a headless Chromium/Playwright run), covering the area you touched.
- When a Playwright browser is needed in this environment, use the pre-installed Chromium; do not reinstall Playwright.

## Code structure (inside `index.html`)

- **`<style>`** — dark color scheme (`color-scheme: dark`), HUD styling, vignette/flash effects, touch-control layout. Mobile-first: the canvas is scaled to fit the viewport and touch-action/user-select are disabled.
- **`<body>`** — `#container` holding the `<canvas id="gameCanvas">`, the `#hud`, overlays, and touch controls (joystick zone, fire and bomb buttons).
- **`<script>`** — a single IIFE-style block with these sections, roughly in order:
  - **Persistence keys** — `STORAGE_*` constants for `localStorage` (best score, mute, difficulty, reduced motion).
  - **Audio** — `ensureAudio`, `beep`, `noiseBurst`, and the `EXPLODE_SFX` map. Audio context is created lazily on first user gesture.
  - **Difficulty and tuning** — `DIFFICULTIES` (spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`.
  - **Input** — keyboard listeners, virtual joystick and buttons for touch, mouse handling on the canvas.
  - **Game state and loop** — `resetGame`, `update(dt)`, `draw()`, `spawnEnemy`, `spawnBoss`, `BOSS_PATTERNS` (bullet-pattern functions), `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`.
  - **Rendering helpers** — `drawPlane`, `drawBossShip`, `drawClouds`, and HUD updaters (`renderHearts`, `renderBombs`, etc.).

## Controls (for reference when testing)

- Move: arrow keys or WASD. Fire: Space (or hold the fire button on touch / mouse down).
- Bomb: X or either Shift. Pause: P or Escape.
- Touch: left-side joystick, right-side fire and bomb buttons (shown only on touch devices).

## Conventions

- Keep the game as a single self-contained `index.html` unless the user asks for a split. Do not add npm dependencies or a build step.
- Do not load external scripts, fonts, or images. Keep assets inline or generated in code.
- Use the existing naming style: `camelCase` for functions and variables, `UPPER_SNAKE_CASE` for constants, and `STORAGE_*` for `localStorage` keys (prefixed `skyfighter.`).
- Keep gameplay tuning in the existing config objects (`DIFFICULTIES`, `BOSSES`, `ENEMY_TYPES`, `KILLS_PER_STAGE`) rather than hard-coding magic numbers in logic.
- Preserve the touch-device path when changing input or layout; test both keyboard and touch behavior when either is affected.
- Respect the reduced-motion setting when adding visual effects (screen shake, flashes, pulses).
- Store any new persisted user preference under a `skyfighter.`-prefixed key and read/write it defensively (`localStorage` may be unavailable).

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-f13hle`). Do not push to other branches without explicit permission.
- Do not create pull requests unless the user explicitly asks.
- Commit messages should describe the gameplay or code change in the imperative mood, with a short body when the reason is not obvious.

## Keeping this file current

Update `CLAUDE.md` when you change the file layout, the section structure of `index.html`, the control scheme, the tuning config names, or the build/test workflow. Keep it factual and short; do not record transient task state here.
