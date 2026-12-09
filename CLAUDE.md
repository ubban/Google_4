# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a single self-contained HTML5 canvas page.

- `index.html` — the entire game: markup, CSS, and JavaScript in one file (~1,700 lines).
- `README.md` — minimal placeholder; there is no other documentation.

There is no build step, package manager, bundler, test suite, or linter. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`). No install step is needed.

## Code layout inside `index.html`

- **`<style>`** (top of file): all CSS. Key ids: `#container`, `#gameCanvas`, `#hud`, `#vignette`, bomb/heart/weapon HUD elements, the title and overlay cards, and the touch controls.
- **`<body>`** (~line 363): DOM for the canvas, HUD, overlays, mobile joystick/fire/bomb buttons, difficulty buttons, boss bar, and the screen-reader live region.
- **`<script>`** (~line 422): one IIFE containing all game logic. Major sections, in order:
  - Storage keys (`skyfighter.*`) and persisted settings (best score, mute, difficulty, reduced motion).
  - Adaptive performance (`trackPerf`) that steps render quality 0–2 based on frame time.
  - `DIFFICULTIES` (easy / normal / hard) and `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes).
  - Audio: Web Audio `beep` / `noiseBurst` helpers and the `sfx` object.
  - HUD rendering and effects (hearts, bombs, flashes, combo pops, stage banners, screen shake).
  - Input: keyboard, touch joystick, fire/bomb buttons, and mouse on the canvas.
  - Entities and spawning: enemies, power-ups, bosses (`spawnBoss`, `updateBoss`, `killBoss`).
  - Weapons and bosses' attack patterns: `fireWeapon`, `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`.
  - Game flow: `resetGame`, `update(dt)`, `loseLife`, `endGame`, `togglePause`.
  - Rendering: `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`.
  - Main loop: `loop(now)`, started from the start button.

Game-tuning constants (spawn rates, enemy speed, lives, bombs, boss HP multiplier, kills per stage) live in `DIFFICULTIES`, `KILLS_PER_STAGE`, and near the top of the script. Prefer changing these over hard-coding numbers in logic.

## Controls (for reference when testing)

- Move: arrow keys or WASD, or the on-screen joystick / mouse on the canvas.
- Fire: Space (hold) or the fire button.
- Bomb: `X`, either Shift, or the bomb button.
- Pause: `P` or `Escape`.

## Conventions

- Keep the game as a single file unless the user asks for a split. Do not introduce external dependencies or CDN scripts.
- Keep the code in the existing IIFE and style (2-space indent, `const`/`let`, plain DOM APIs, no frameworks).
- Respect the existing accessibility and mobile work: the `prefers-reduced-motion` setting, the `aria-live` announcer (`announce()`), `touch-action: none`, and safe-area insets. Don't regress them.
- Persisted state uses `localStorage` with the `skyfighter.` prefix. Wrap new storage reads and writes in try/catch, since storage can be unavailable (private windows, blocked site data).
- Any new audio should go through the `sfx` helpers and the `ensureAudio()` gate, so it respects mute and browser autoplay rules.

## Verifying changes

There are no automated tests. After changing game logic or markup:

1. Load `index.html` in a browser and check the console for errors.
2. Play through at least one stage and one boss fight on the affected difficulty.
3. Check the mobile layout (narrow viewport, touch controls) if the HUD, CSS, or input code changed.

For a headless check, Playwright with Chromium works; launch it without a pinned executable and load the file via `file://`.

## Git

- Development branch for this work: `claude/gifted-tesla-c725st`. Commit and push there.
- Commit messages should describe the gameplay or code change in the imperative mood.
- Do not open a pull request unless the user asks for one.
