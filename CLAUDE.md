# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a single-page browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. The entire game lives in one file, `index.html` (inline CSS, inline JavaScript, no external assets). `README.md` is a placeholder.

There is no build step, package manager, bundler, framework, or test suite. Nothing needs to be installed.

## Repository layout

- `index.html` — the whole game (~1,670 lines):
  - `<style>` (lines ~10–361): dark theme, canvas layout, HUD, touch controls, overlays.
  - `<body>` (lines ~362–421): `#container` with the game canvas, HUD elements (`#hud`, `#bossBarWrap`, `#topBar`), touch controls (`#touchControls`), and the start/pause overlay (`#overlay`).
  - `<script>` (starts line ~422): one IIFE (`'use strict'`) containing all game logic.
- `README.md` — project name placeholder.
- `CLAUDE.md` — this file.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- For a quick smoke check, load the page in a headless browser and confirm there are no console errors. Playwright is the usual choice.
- Because there are no automated tests, verify gameplay changes by playing them, or by a scripted headless run, and say so explicitly in summaries.

## Code structure inside the script

Key sections, roughly in file order:

- **Elements and storage keys**: DOM references at the top; `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`).
- **Config constants**:
  - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rates, enemy speed, shoot chance, lives, bombs, and boss HP multiplier.
  - `KILLS_PER_STAGE` (18) and `THEMES` (six stage backgrounds, cycled by stage).
  - `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), each with a `minStage` gate.
  - `BOSSES` (six bosses, one per stage cycle) and `BOSS_PATTERNS` (attack patterns, indexed by design).
- **Audio**: a tiny synthesized SFX layer (`beep`, `noiseBurst`, and the `sfx` map). Audio is created lazily by `ensureAudio()` after a user gesture.
- **Sizing and input**: fixed logical canvas `BASE_W × BASE_H` (480 × 720) scaled by `resize()`. Keyboard (`keys` map), touch joystick, and fire/bomb buttons.
- **Game state and loop**: `resetGame()`, `update(dt)`, `draw()`, and `loop(now)`. `update` handles movement, firing, spawning, collisions, and stage progression. `draw` renders everything; the loop uses a delta-time step.
- **Weapons and power-ups**: `fireWeapon()` (vulcan / laser, levels 1–3), `applyPowerUp()` (`life`, `bomb`, `weapon`), `maybeSpawnPowerUp()`.
- **Bosses**: `spawnBoss()`, `updateBoss()`, `killBoss()`, and the pattern helpers (`fireRadial`, `fireAimedSpread`, `fireCross`, `fireHomingSeeded`, and others).
- **Game flow**: `loseLife()`, `endGame()`, `togglePause()`, `useBomb()`.

### Controls

- Move: arrow keys or WASD; touch joystick on the left.
- Fire: hold Space; touch fire button.
- Bomb: X or Shift; touch bomb button.
- Pause: P or Escape.

## Conventions

- **Keep it one file.** Add new CSS, markup, and JS to `index.html` unless the user asks for a split. Do not introduce a build system or dependencies without asking.
- **Use the existing style**: 2-space indentation, single quotes in JS, `const`/`let`, ES2015+ features already in use, and the `'use strict'` IIFE scope. Do not add globals.
- **Gameplay tuning** belongs in the config constants (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coded in logic.
- **Respect the existing accessibility work**: keep the `prefers-reduced-motion` handling, the `srLive` live region (via `announce()`), and `touch-action`/`user-select` settings intact when editing.
- **Persistence**: use the `skyfighter.*` localStorage keys; do not rename them, since that would reset players' saved best score and settings.
- **Keep the canvas logic frame-rate independent**: use the `dt` argument in `update`, not fixed per-frame steps.

## Git

- Default development branch for this work: `claude/gifted-tesla-drzb66`. Commit and push there; do not push to other branches without explicit permission.
- Do not open pull requests unless the user asks.
- Commit messages: short imperative subject line, with a body when the change is non-trivial.
