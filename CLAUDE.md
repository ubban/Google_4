# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free web project. Its only game is **Sky Fighter**, a Raiden-style vertical shoot-em-up that runs in the browser on a 2D canvas.

- The entire game lives in a single file: `index.html` (~1,670 lines: inline `<style>`, markup, and one inline `<script>` wrapped in an IIFE).
- `README.md` is a placeholder and contains no setup instructions.
- There is no build step, package manager, test suite, linter, or CI configuration. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/index.html
```

## Code layout inside `index.html`

- **`<style>`** (around lines 10–361): HUD, glassmorphic overlay card, pill-style stat badges, touch controls, reduced-motion styles, and the vignette/flash effects. Colors and layout live here, not in JS.
- **`<body>` markup** (around lines 362–421): `#container` holds the `<canvas id="gameCanvas">`, HUD (`#hud`), boss bar, combo/stage popups, top bar (mute, reduced-motion, pause), touch controls, and `#overlay` (title card, difficulty buttons, start button).
- **`<script>`** (starts around line 422): a single IIFE with `'use strict'`. Sections, roughly in order:
  - DOM references and `STORAGE_*` keys
  - Adaptive quality (`trackPerf`, `quality` 0–2): lowers effect detail when frame time is poor
  - Tuning tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`
  - Audio: `ensureAudio`, `beep`, `noiseBurst`, and `EXPLODE_SFX`. Audio is synthesized with WebAudio, with no sound files.
  - HUD and effect helpers: hearts, bombs, combo pop, stage banner, screen shake, `flashHit`/`flashBomb`
  - Layout and input: `resize` (fixed logical canvas `BASE_W` × `BASE_H` = 480 × 720, scaled to fit), keyboard, mouse, and touch handlers, joystick
  - Game state: `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `useBomb`, `fireWeapon`, `addScore`/`breakChain` (kill-chain multiplier)
  - Boss patterns: `BOSS_PATTERNS` and the `fire*` helpers, driven by `updateBoss`/`killBoss`
  - Rendering: `drawPlane`, `drawBossShip`, `drawClouds`, `draw()`
  - Flow: `loseLife`, `endGame`, `togglePause`, `loop(now)` (fixed `dt` clamped to 0.05 s), then the start-button handler

## Conventions

- **Keep it one file.** New game code goes into the existing `<script>` IIFE and its matching section, not into separate files or modules, unless the user asks for a split.
- **Use the existing tuning tables.** Add new enemies, bosses, themes, and difficulty values as entries in `ENEMY_TYPES`, `BOSSES`, `THEMES`, and `DIFFICULTIES` rather than hard-coding numbers in logic.
- **Time-based movement.** Update logic takes `dt` in seconds. Multiply per-frame motion by `dt` so behavior does not depend on frame rate.
- **Persistence keys.** Stored values use the `skyfighter.*` prefix. Reuse the existing `STORAGE_*` constants and keep the `localStorage` reads/writes wrapped so the game still works when storage is unavailable (private mode, blocked site data). Do not rename existing keys without a migration, because it would reset players' best scores.
- **Accessibility.** Respect the reduced-motion setting (`reducedMotion`, `body.reduced-motion`) for any new screen shake, flashing, or pulsing. Announce important state changes through `announce()` for screen readers.
- **Input parity.** Any new control must work with keyboard, mouse, and touch. Touch controls are shown only on touch devices (`#touchControls.enabled`), and the mobile layout must not add horizontal page scroll.
- **Audio.** New sounds should be built with `beep`/`noiseBurst` and go through `ensureAudio()`, which must be called from a user gesture because browsers block audio before one.
- **Style.** Match the surrounding code: 2-space indentation, single quotes in JS, `const`/`let`, no frameworks, no external assets or CDN links.

## Working in this repo

- Work on the branch the task names. Do not push to other branches without explicit permission.
- Do not create pull requests unless the user explicitly asks.
- Before committing, open the game in a browser (or a headless Chromium) and check that the overlay, a full game start, and pausing still work. There are no automated tests to rely on.
- Keep commits focused. Commit messages should describe the gameplay or code change, not the tooling used.

## Things to avoid

- Adding a build system, bundler, framework, or package.json without a request.
- Moving the game into multiple files or fetching remote scripts or fonts.
- Changing `BASE_W`/`BASE_H` or the fixed-step assumptions without checking collision, spawn, and boss-pattern geometry, which all depend on them.
- Removing the `dt` clamp in `loop()`. Without it, a tab that was backgrounded would teleport every object on resume.
