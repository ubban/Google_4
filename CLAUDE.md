# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single HTML5 canvas page in `index.html`. `README.md` is a placeholder and has no project description.

## Layout

- `index.html` (~1,670 lines) — the whole game: markup, inline `<style>`, and one inline `<script>` IIFE. No external assets, libraries, or network calls.
- `README.md` — placeholder only.

There is no `package.json`, build step, bundler, test suite, or linter. Do not add one unless asked.

## Running it

Open `index.html` in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`). No install step is needed.

## Code structure inside `index.html`

The script is one `(function () { 'use strict'; ... })()` block. Sections, in file order:

- **DOM refs and constants** — element lookups, `STORAGE_*` localStorage keys (`skyfighter.bestScore`, `.muted`, `.difficulty`, `.reducedMotion`).
- **Tuning tables** — `DIFFICULTIES` (easy/normal/hard: spawn rate, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (6 stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (6 bosses, cycled by stage).
- **Audio** — lazily created via `ensureAudio()`; SFX are synthesized with `beep()` and `noiseBurst()`. Mute is persisted.
- **Input** — keyboard (`keys[]` map), touch joystick + fire/bomb buttons (shown only on touch devices), and mouse on the canvas.
- **Game state** — `resetGame()`, `update(dt)`, `draw()`, and a `loop(now)` driven by `requestAnimationFrame`. `dt` is clamped to 0.05 s.
- **Weapons and bosses** — `fireWeapon()`, `applyPowerUp()`, and boss attack-pattern helpers (`fireRadial`, `fireAimedSpread`, `fireCross`, etc.) collected in `BOSS_PATTERNS`; `updateBoss()` / `killBoss()`.
- **Adaptive quality** — `trackPerf()` steps a `quality` level (0–2) up or down based on the rolling average frame time. It is a performance hook; check it before changing draw cost.
- **Persistence and end of game** — `loseLife()`, `endGame()` (writes the best score to localStorage), and pause via `togglePause()`.

## Controls (for reference when testing)

- Move: arrow keys / WASD (via the `keys` map) or mouse on the canvas; touch joystick on touch devices.
- Fire: hold Space or the fire button.
- Bomb: `X` or Shift (limited per difficulty).
- Pause: `P` or Escape.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. The single-file layout is deliberate.
- Use `const`/`let`, the existing 2-space indentation, and the `STORAGE_*` constants for any new persisted value. Wrap new localStorage access in the same pattern the file already uses.
- Tune balance by editing the tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `KILLS_PER_STAGE`) rather than hard-coding numbers in logic.
- Preserve accessibility hooks: `announce()` for screen-reader text, and the reduced-motion setting (`skyfighter.reducedMotion`) that gates screen shake and similar effects.
- Keep the mobile layout working: the page uses a 480×720 logical canvas scaled by `resize()`, and the `viewport` meta disables user zoom.

## Verifying changes

No automated tests exist. For gameplay or rendering changes, load `index.html` in a browser and play through at least one stage and one boss, checking the HUD, pause, game over, and best-score persistence. Check the touch layout too if the change touches controls or layout.

## Git

- Develop on the branch the environment specifies; do not push to other branches without permission.
- Do not open a pull request unless asked.
