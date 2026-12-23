# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free browser game, **Sky Fighter**: a Raiden-style vertical shoot-em-up rendered on a `<canvas>`.

The entire game lives in a single file, `index.html`:
- Markup and layout at the top (overlay menus, HUD, touch controls, canvas).
- All CSS in an inline `<style>` block.
- All JavaScript in one inline `<script>` IIFE (`(function () { 'use strict'; ... })();`).

`README.md` is a placeholder and contains no setup instructions.

## Running and testing

- There is no build step, package manager, or test suite. Open `index.html` directly in a browser, or serve the directory with any static server.
- No linter or formatter is configured. Match the existing style (2-space indent, single quotes, `const`/`let`, arrow callbacks).
- Verify gameplay changes by actually playing them in a browser (keyboard and, if relevant, touch layout). Reading the code is not enough for changes to timing, collisions, or rendering.

## Code map (inside the `<script>` IIFE)

- **Constants:** `DIFFICULTIES` (spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled by stage).
- **Persistence:** `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Keep the prefix and keep reads defensive (`Number(...) || 0`, null checks).
- **Performance:** `trackPerf` adapts a `quality` level (0–2) from a rolling frame-time average. Respect `quality` and `reducedMotion` when adding visual effects.
- **Audio:** `ensureAudio()` must run from a user gesture before any sound plays. Sound effects go through `beep` / `noiseBurst` and the `sfx` helpers; respect `muted`.
- **Input:** keyboard handlers at the `window` level, touch joystick and fire/bomb buttons, and mouse on the canvas. Keys: arrows/WASD move, Space fires, X or Shift bombs, P or Escape pauses.
- **Game state:** `resetGame()` initializes state; `update(dt)` advances the simulation; `draw()` renders. `loop(now)` drives both via `requestAnimationFrame`, with `dt` clamped to 0.05 s.
- **Weapons and power-ups:** `fireWeapon`, `applyPowerUp`, and the boss attack helpers (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`) driven by `BOSS_PATTERNS`.
- **Scoring and combos:** `addScore`, `breakChain`.
- **Lives and game over:** `loseLife`, `endGame`, `togglePause`.
- **Rendering:** `drawPlane`, `drawBossShip`, `drawClouds`, `draw`.

Logical resolution is `BASE_W` x `BASE_H` (480 x 720); `resize()` scales the canvas to the window.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split files. If you do split, update this document.
- Preserve the existing accessibility hooks: the `srLive` live region (`announce()`), `aria-*` attributes on controls, and the reduced-motion option.
- Keep the game playable on touch devices. The touch controls are shown only when `isTouchDevice` is true.
- Do not add external network requests, CDNs, or third-party dependencies without asking first.
- Prefer small, local changes. Constants for balance live in the `DIFFICULTIES`, `ENEMY_TYPES`, and `BOSSES` tables; tune them there rather than hard-coding numbers in logic.

## Git

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-anh1at`). Do not push to other branches without explicit permission.
- Do not create pull requests unless explicitly asked.
- Commit messages should be short and imperative, describing the change (for example, `Add Sky Fighter: ...`).
