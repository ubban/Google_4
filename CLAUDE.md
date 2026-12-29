# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs entirely in the browser as a single self-contained file, `index.html`. There is no build step, no bundler, no framework, and no package manager.

Repository contents:

- `index.html` — the whole game: inline `<style>`, markup, and one inline `<script>` (an IIFE wrapping all game logic). Rendering is a 2D `<canvas>`; audio is synthesized with the Web Audio API (no audio files).
- `README.md` — minimal project title.
- `CLAUDE.md` — this file.

## Running and testing

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There is no test suite, linter, or build. Verify changes by loading the page and playing: start a game, check the affected system, and watch the browser console for errors.
- For UI or gameplay changes, prefer checking in a real browser (desktop and a narrow/touch viewport) rather than relying on reading the code alone.

## Code map (inside `index.html`)

- **Styles** (`<style>`): HUD, overlay, stage banner, vignette/flash effects, touch controls, `body.reduced-motion` overrides.
- **Markup**: canvas `#gameCanvas`, HUD elements (score, best, multiplier, weapon, hearts, bombs), overlay menu with difficulty buttons (`.diffBtn`), mute/motion/pause buttons, boss bar, and touch controls (joystick, fire, bomb).
- **Script state**:
  - `STORAGE_*` keys (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`) persisted in `localStorage`.
  - `DIFFICULTIES` — per-difficulty spawn rates, enemy speed, shoot chance, starting lives/bombs, and boss HP multiplier.
  - `THEMES` — six stage backgrounds, cycled by `(stage - 1) % THEMES.length`.
  - `ENEMY_TYPES` — `grunt`, `interceptor`, `tank` (with `minStage` gating).
  - `BOSSES` — six bosses, cycled per stage, with their own HP multiplier.
  - `KILLS_PER_STAGE = 18`; a boss spawns once the stage quota is met.
- **Game loop**: `loop(now)` clamps `dt` to 0.05s, tracks performance, and calls `update(dt)` then `draw()` while running and not paused. `update` handles spawning, collisions, and the player; `draw` handles rendering.
- **Adaptive quality**: `trackPerf` adjusts `quality` (0 full, 1 medium, 2 low) based on frame timing; it gates expensive effects such as `shadowBlur`.
- **Weapons**: `fireWeapon` with two weapon types (`vulcan`, `laser`), each with levels 1–3. Weapon power-ups raise the level, and after level 3 they toggle the weapon type.
- **Power-ups**: `maybeSpawnPowerUp` drops `life`, `bomb`, or `weapon` pickups; `applyPowerUp` applies them.
- **Bombs**: `useBomb` clears enemy bullets and enemies and deals fixed damage to the boss. Triggered by the `X` or `Shift` keys or the touch bomb button.
- **Damage**: `loseLife` grants 1.5s of invulnerability, breaks the combo chain, and ends the game at zero lives.
- **Audio**: `ensureAudio` creates the `AudioContext` on first user gesture; `sfx` holds the synthesized sound effects. Respect `muted`.
- **Accessibility**: `announce` writes to the `#srLive` ARIA live region; reduced-motion disables screen shake/flash/banner animation.

## Controls

- Move: arrow keys / WASD, mouse (move the pointer over the canvas to steer), or the on-screen joystick on touch devices.
- Fire: hold Space, hold the mouse button on the canvas, or hold the on-screen fire button.
- Bomb: `X` or `Shift`, or the bomb button.
- Pause: `P` or `Esc`.

## Conventions

- Keep the game as a single self-contained `index.html` unless the user asks to split it. Do not introduce a build step or external dependencies without a clear reason.
- Stay in the existing style: an IIFE with `'use strict'`, `const`/`let`, camelCase identifiers, `SCREAMING_CASE` for constant tables, and two-space indentation.
- Keep HTML `id`s used by the script in sync with the markup. `document.getElementById` returns `null` for a missing id, and the script will throw when it first uses that element.
- When adding enemy types, bosses, or themes, extend the existing tables rather than hard-coding special cases.
- Any new persisted setting should get a `skyfighter.*` localStorage key and a default that matches existing behavior.
- Keep both desktop (keyboard/mouse) and touch controls working when changing input handling.
- Preserve `prefers-reduced-motion` / `body.reduced-motion` behavior when adding visual effects.

## Git

- Development branch for this repo: `claude/gifted-tesla-0oxub3`. Commit and push there; do not push to other branches without permission.
- Do not open pull requests unless explicitly asked.
