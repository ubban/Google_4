# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. The entire game is one self-contained file, `index.html`: markup, CSS, and JavaScript (inline `<style>` and a single IIFE inside `<script>`). It draws to a `<canvas id="gameCanvas">` and uses Web Audio for sound effects.

`README.md` is a stub and has no usage or setup instructions.

## Running the game

There is no build step, package manager, or dev server. Open `index.html` directly in a browser, or serve the directory with any static file server. Nothing else is required.

## Testing and verification

The repo has no automated tests, linter, or CI configuration. To verify a change, load the page in a browser and play through the affected behavior. Do not claim tests pass when none exist.

## Code layout inside `index.html`

- **`<head>`**: meta tags, an inline SVG favicon, and the `<style>` block. Layout is a fixed full-viewport flex container with the canvas centered and scaled to fit. Touch is disabled with `touch-action: none`.
- **`<body>`**: the canvas, the HUD, and the start/pause overlays.
- **`<script>`**: one IIFE that holds all game state and logic. Key sections, roughly in file order:
  - `STORAGE_*` constants (`localStorage` keys, see below).
  - `DIFFICULTIES`: per-difficulty tuning (spawn rates, enemy speed, shot chance, lives, bombs, boss HP multiplier).
  - `KILLS_PER_STAGE`, `THEMES` (sky palettes per stage), `ENEMY_TYPES`, `BOSSES`.
  - Audio: `ensureAudio`, `beep`, `noiseBurst`, and the `EXPLODE_SFX` map.
  - Input: keyboard handlers, plus joystick and pointer helpers near `resize`.
  - Game loop: `resetGame`, `update(dt)`, `draw()`, and `loop(now)`, which caps `dt` at 0.05 s.
  - Combat and bosses: `fireWeapon`, `useBomb`, `BOSS_PATTERNS` and its `fire*` helpers, `updateBoss`, `killBoss`, `loseLife`, `endGame`.

## Controls

- Keyboard: `KeyP` or `Escape` toggles pause. `KeyX` or either `Shift` uses a smart bomb.
- Space is captured with `preventDefault` so it does not scroll the page.
- Pointer and touch input are supported through the joystick and canvas-point helpers.

## Persistence

Per-player settings and scores are stored in `localStorage` under these keys:

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

Any new persisted setting should use the `skyfighter.` prefix and be read and written through the existing `STORAGE_*` constants.

## Conventions

- Keep the game as a single file unless the user asks for a restructure. Adding a bundler, framework, or extra files is a larger change and needs the user's go-ahead.
- Follow the existing style: 2-space indentation, `const` for constants, `UPPER_SNAKE_CASE` for tuning tables, and small named functions in the IIFE scope. Do not leak new globals to `window`.
- Tune gameplay through the `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, and `BOSS_PATTERNS` tables rather than hard-coding numbers into the update logic.
- Keep the layout working on phones (the viewport meta disables zoom, and the canvas scales to the container).
- Respect the reduced-motion setting when adding screen shake, flashes, or other motion effects.
- Animation time comes from `dt` in seconds. Use it instead of frame counts so gameplay speed does not depend on frame rate.
