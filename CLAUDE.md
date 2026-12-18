# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas game.

- `index.html` — the entire game: markup, CSS, and one inline `<script>` (an IIFE, `'use strict'`). No build step, no dependencies, no package manager.
- `README.md` — placeholder title only.

There is no test suite, linter, or CI configuration in the repo.

## Running and checking changes

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There is nothing to install or compile. After editing, reload the page and verify the change in the browser.
- For UI or gameplay changes, exercise the real game (start screen, a stage, boss, game over) rather than relying on reading the code.

## Code layout inside `index.html`

- **Head / CSS**: viewport meta disables zoom (touch game). Styling is organized around the `#hud` pill stats, `#vignette` low-health pulse, `#flash` hit flash, overlay card, and touch controls.
- **Constants** (top of the script):
  - `STORAGE_*` keys — all `localStorage` keys are prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`).
  - `DIFFICULTIES` — `easy` / `normal` / `hard` tuning: spawn rates, enemy speed, enemy shot chance, starting lives and bombs, boss HP multiplier.
  - `KILLS_PER_STAGE` — kills needed before a stage boss warning.
  - `THEMES` — sky palettes cycled per stage.
- **Systems**: adaptive quality (`trackPerf` drops visual quality when frame time is high), a WebAudio `sfx` / `beep` / `noiseBurst` synth (no audio assets), input handling for keyboard, mouse, and touch joystick, and a fixed-step-style `update(dt)` / `draw()` / `loop(now)` game loop.
- **Gameplay**: weapons (Vulcan / Laser, 3 power levels), limited smart bombs (`useBomb`), kill-chain score multiplier (`addScore`, `breakChain`), power-ups (`applyPowerUp`), and stage bosses with several attack patterns (`fire*` helpers, `updateBoss`, `killBoss`).
- **Accessibility**: `announce()` writes to a live region; a reduced-motion setting and mute / pause controls exist and should keep working when changed.

## Conventions

- Keep the game as a single self-contained file unless the user asks for a split. Do not add a bundler, framework, or npm dependencies without a clear reason.
- Prefer small, targeted edits. The script is one IIFE, so new helpers should sit alongside related code and use the existing `const`/`let` naming style (camelCase; `UPPER_SNAKE` for constants).
- Keep the touch and keyboard paths in sync: any new control needs both.
- Persist user settings only through the existing `skyfighter.*` keys, and wrap new storage access in the same pattern the file already uses.
- Keep the mobile layout working (`touch-action: none`, safe-area insets, `resize()` behavior).
- Do not commit generated or temporary files; the repo currently holds only `README.md`, `index.html`, and this file.

## Git

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-gounuf`). Do not push to other branches without explicit permission.
- Do not open pull requests unless the user explicitly asks for one.
