# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single-file HTML5 canvas game.

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (one inline `<script>` wrapped in an IIFE).
- `README.md` — minimal project readme.

There is no build step, no package manager, no bundler, and no test suite. The game runs by opening `index.html` in a browser.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- Test on both desktop (keyboard/mouse) and a touch-sized viewport, since the game ships touch controls and a mobile-friendly viewport.
- There are no automated tests or linters configured. Verify changes by playing the game in a browser and checking the browser console for errors.

## Code layout inside `index.html`

The script is organized into commented sections. Keep new code in the matching section:

- **Element references and constants** — DOM lookups (`overlay`, `scoreEl`, `heartsEl`, …) and `STORAGE_*` keys at the top of the script.
- **Adaptive performance** (`trackPerf`) — samples frame time and lowers/raises a `quality` level.
- **Difficulty** (`DIFFICULTIES`) — per-level tuning: `spawnBase`, `spawnMin`, `enemySpeed`, `enemyShootChance`, `lives`, `bombs`, `bossHpMul`. Easy / normal / hard.
- **Stages and bosses** (`KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`) — stage-based waves end in a multi-pattern boss fight.
- **Audio** (`ensureAudio`, `beep`, `noiseBurst`, `sfx`) — Web Audio synthesized sound effects; no audio files.
- **HUD / feedback** — hearts, bombs, combo pop-ups, stage banner, screen shake, hit flash, vignette.
- **Input** — keyboard (`keydown`/`keyup` on `window`), mouse on the canvas, and touch joystick plus fire/bomb buttons.
- **Game state** (`resetGame`, `update`, `draw`, `loop`) — `update(dt)` advances simulation, `draw()` renders, and `loop(now)` drives both via `requestAnimationFrame`. `dt` is clamped to 50 ms.

### Controls (for reference when testing)

- Move: arrow keys / WASD, or drag on the canvas / touch joystick.
- Fire: hold Space (or the fire button on touch).
- Bomb: `X` or Shift (or the bomb button).
- Pause: `P` or Escape.

## Persistence

The game uses `localStorage` with these keys. Keep them stable; changing a key silently resets a player's saved value.

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

Reads and writes should tolerate missing or invalid values (the existing code uses `|| 0` / `|| 'normal'` fallbacks).

## Conventions

- **Single file.** Keep the game in `index.html` unless there is a clear reason to split it. Do not add a build system or framework without an explicit request.
- **No external dependencies.** Keep fonts, sounds, and graphics self-contained (system font stack, Web Audio, canvas drawing, inline SVG data URIs). Do not add CDN links.
- **Match the existing style.** 2-space indentation, `const`/`let` (no `var`), arrow functions for callbacks, section comments in the `// ---------- Name ----------` form, and the `'use strict'` IIFE wrapper.
- **Tune through constants.** Prefer adjusting the values in `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, and `BOSS_PATTERNS` over hard-coding numbers in logic.
- **Respect accessibility settings.** The game has a reduced-motion option and a live region (`srLive`) for announcements; new screen-shake, flash, or animation effects should honor `reducedMotion`, and important state changes should use `announce()`.
- **Mobile first.** Keep layout working inside `env(safe-area-inset-*)`, keep `touch-action: none` on interactive surfaces, and keep the canvas scaled via `resize()` against `BASE_W` × `BASE_H` (480 × 720).

## Git

- Develop on the branch assigned for the session; do not push to `main` without explicit permission.
- Keep commits focused, and write the subject in the imperative mood to match the existing history (e.g. `Add Sky Fighter: …`).
- Do not open pull requests unless explicitly asked.
