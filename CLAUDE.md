# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a single-file browser game, **Sky Fighter** — a Raiden-style vertical shoot-em-up.

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (inline `<script>`, wrapped in an IIFE, no build step, no dependencies).
- `README.md` — minimal. Currently contains only a stray timestamp line, not real documentation.
- There is no package manager, test suite, linter, or build configuration.

## Running the game

No build is needed. Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server` and visit `/index.html`).

Because there is no tooling, verification is manual: load the page, play through a stage, and check the browser console for errors.

## Architecture (inside `index.html`)

The script is organized by `// ----------` section comments. Key pieces:

- **DOM refs and constants** — element lookups at the top of the IIFE; `STORAGE_*` keys for `localStorage`.
- **Config tables** — `DIFFICULTIES` (spawn rates, enemy speed, lives, bombs, boss HP multiplier), `THEMES` (background palettes, one per stage), `ENEMY_TYPES` (grunt / interceptor / tank), `BOSSES` (six bosses), `BOSS_PATTERNS` (bullet-pattern functions).
- **Adaptive performance** — `trackPerf` samples frame times and steps a `quality` level (0–2) up or down to shed rendering work on slow devices.
- **Audio** — Web Audio API synthesis (`beep`, `noiseBurst`); `ensureAudio()` lazily creates the context on first user gesture. Respects the mute toggle.
- **Input** — keyboard (`keys` map, keyed by `KeyboardEvent.code`), and touch (virtual joystick + fire/bomb buttons, shown only on touch devices).
- **Game state and loop** — `resetGame()`, `update(dt)`, `draw()`, driven by `requestAnimationFrame` in `loop(now)`. `dt` is clamped to 50 ms.
- **Stages and bosses** — `KILLS_PER_STAGE` kills advance the stage; stage themes cycle through `THEMES`. Bosses are spawned by `spawnBoss()`, and `updateBoss` / `killBoss` manage their phases and rewards.
- **Game flow** — `loseLife()`, `endGame()`, `togglePause()`. The best score is written to `localStorage` on game over.

### Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | Arrows or WASD | Virtual joystick |
| Fire (hold) | Space | Fire button |
| Bomb | X or Shift | Bomb button |
| Pause | P or Esc | — |

### Persisted settings

Stored in `localStorage` under `skyfighter.*`: `bestScore`, `muted`, `difficulty`, `reducedMotion`. Reduced motion defaults to the `prefers-reduced-motion` media query when no preference is saved.

## Conventions

- Keep the game self-contained in `index.html`. Do not add external scripts, stylesheets, or fonts without a clear reason, since the game is meant to open directly from disk.
- Keep the code inside the existing IIFE and `'use strict'`. Do not leak globals.
- Add new tuning values to the existing config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hardcoding magic numbers in update/draw logic.
- Preserve accessibility hooks when changing UI: the `srLive` live region (`announce()`) for status changes, and the reduced-motion path (`screenShake` and the flash effects already respect `reducedMotion`; new effects should too). Note that the page has very few ARIA attributes, so add them when touching controls.
- Preserve the adaptive quality path: new expensive effects should degrade at `quality >= 1` and `quality >= 2`.
- Canvas is a fixed logical size of `BASE_W` × `BASE_H` (480 × 720), scaled to fit by `resize()`. Keep game coordinates in that space.

## Git workflow

- Develop on the branch specified for the session (currently `claude/gifted-tesla-uw1u4e`). Do not push to other branches without explicit permission.
- Do not open pull requests unless explicitly asked.
