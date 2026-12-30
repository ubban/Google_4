# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-'em-up that runs in the browser on a single HTML canvas.

- `index.html` — the whole game: markup, CSS (`<style>`), and JavaScript (one IIFE in a `<script>` block).
- `README.md` — minimal project readme.

There is no build step, no package manager, no bundler, and no test suite. Open
`index.html` directly in a browser (or serve the directory with any static server) to run it.

## Repository layout

- Single-file app: keep changes inside `index.html` unless there is a clear reason to split files.
- The JavaScript lives in one `(function () { 'use strict'; ... })();` block. Nothing is exposed
  on `window`; keep it that way unless a feature needs it.
- Game tuning lives in top-level `const` tables near the top of the script:
  - `DIFFICULTIES` — spawn rates, enemy speed, enemy fire chance, lives, bombs, boss HP multiplier.
  - `KILLS_PER_STAGE` — kills needed to advance a stage.
  - `THEMES` — per-stage sky/cloud/sun palettes (cycled by stage).
  - `ENEMY_TYPES` — grunt, interceptor (weaving), tank (multi-hit).
  - `BOSSES` — boss names, colors, and HP multipliers.
  - `BOSS_PATTERNS` — boss bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring).
- Persistence uses `localStorage` with keys prefixed `skyfighter.`:
  `bestScore`, `muted`, `difficulty`, `reducedMotion`. Preserve these keys so saved player data keeps working.

## Architecture notes

- **Main loop:** `loop(now)` → `update(dt)` → `draw()`, driven by `requestAnimationFrame`.
- **Adaptive quality:** `trackPerf(dt)` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low)
  up or down to protect frame rate. Respect this when adding expensive effects.
- **Reduced motion:** the `reduced-motion` body class and the `reducedMotion` flag. `screenShake()` already
  dampens magnitude and duration when it is on. New visual effects that shake or flash should honour it too.
- **Audio:** Web Audio API, created lazily by `ensureAudio()` (browsers require a user gesture first).
  SFX helpers are `beep`, `noiseBurst`, and `EXPLODE_SFX`. Mute is honoured in these helpers.
- **Accessibility:** `announce()` writes to the `srLive` ARIA live region for screen readers. Use it for
  important state changes (stage clear, game over, pause).
- **Rendering:** the canvas uses a fixed logical size `BASE_W × BASE_H` (480 × 720), scaled by `resize()`.
  Game coordinates are in logical pixels; do not use CSS pixels for gameplay math.
- **Input:**
  - Keyboard: arrows/WASD move, Space fire, X or Shift bomb, P or Esc pause.
  - Mouse: move to steer, click to fire (`canvasPointFromEvent`).
  - Touch: left-side joystick (`joystick*` functions), FIRE and BOMB buttons.

## Conventions

- Plain ES2015+ JavaScript, `const`/`let`, arrow functions where they read well. No frameworks, no dependencies.
- Keep the code style of the file: two-space indentation, single quotes in JS, short section comments
  such as `// ---------- Section ----------`.
- Prefer small, local edits. Do not reformat unrelated code.
- Do not add external CDN scripts or fonts without a clear need; the game should work offline.

## Working in this repo

- Before committing, open `index.html` in a browser (or a headless Chromium) and check:
  the title screen loads, a game starts, shooting and bombs work, pause works, and the game-over
  overlay appears. There are no automated tests yet.
- When you change a tuning constant, mention the gameplay effect in the commit message.
- Branch work normally lands on the branch named in the session instructions. Do not push to other
  branches without permission.
- Do not commit editor or OS junk files, and do not commit anything containing secrets.
