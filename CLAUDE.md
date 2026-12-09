# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs as a single
self-contained HTML5 canvas page. There is no framework, no bundler, no package
manager, and no test suite.

Files that matter:

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript
  (one inline `<script>` wrapped in an IIFE, `'use strict'`).
- `README.md` — project title only.
- `CLAUDE.md` — this file.

## Running and verifying

- There is no build step. Open `index.html` directly in a browser, or serve the
  directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests, linters, or formatters configured. Verify changes
  by playing the game in a browser. For a quick syntax check of the inline script,
  extract it and run `node --check` on the extracted file.
- When changing visuals or HUD layout, check both desktop and a phone-sized
  viewport, since the game supports touch controls and resizes the canvas to fit.

## Code layout inside `index.html`

The script is organized into commented sections. Keep new code in the matching
section rather than adding new top-level globals.

1. **DOM references** — `document.getElementById` lookups at the top.
2. **Storage keys** — `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`,
   `STORAGE_REDUCED` (all `skyfighter.*` in `localStorage`).
3. **Adaptive performance** — `trackPerf` lowers the `quality` level (0–2) when the
   average frame time is too slow and raises it again when there is headroom.
4. **Tuning tables** — `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky
   palettes), `ENEMY_TYPES`, `BOSSES`. Balance changes usually belong here.
5. **Audio** — a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, `sfx`).
   Audio is created lazily on the first user gesture.
6. **HUD and effects** — hearts, bombs, combo pops, stage banner, screen shake,
   hit/bomb flashes.
7. **Input** — keyboard (`keys` map), touch joystick and buttons, mouse on canvas.
8. **Game state and update** — `resetGame`, `update(dt)`, spawning, weapons,
   power-ups, bomb, lives, game over.
9. **Boss logic** — `BOSS_PATTERNS` (bullet-pattern functions), `updateBoss`,
   `killBoss`, `spawnBoss`.
10. **Rendering** — `draw`, `drawPlane`, `drawBossShip`, `drawClouds`.
11. **Main loop** — `loop(now)` uses `requestAnimationFrame`; `dt` is clamped to
    0.05 s so long frames do not teleport objects.

## Game facts to keep consistent

- Base canvas resolution is **480 × 720**; the canvas is CSS-scaled to fit the
  window (max scale 1.6×).
- Controls: move with arrow keys or WASD; hold Space to fire (or the fire button on
  touch); X or Shift drops a smart bomb; P or Escape pauses.
- Stages advance after `KILLS_PER_STAGE` (18) kills. Each stage cycles through
  `THEMES`, and bosses come from `BOSSES`.
- Difficulty (`easy` / `normal` / `hard`) sets lives, bombs, spawn rates, enemy
  shoot chance, and boss HP multiplier.
- Best score, mute, difficulty, and reduced-motion settings persist in
  `localStorage`. The storage calls are not wrapped in `try/catch` (the only `try`
  is around `AudioContext` creation), so guard new storage access, since storage can
  be blocked in private windows.
- Respect `prefers-reduced-motion`: the `reducedMotion` flag and the
  `body.reduced-motion` class turn off shake, flashes, and similar effects.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not add a
  build system, dependencies, or external CDN scripts without asking first.
- Match the existing style: 2-space indentation, single quotes in JS, `const` by
  default, arrow functions for callbacks, and section comments using
  `// ---------- Name ----------`.
- Use `dt`-based (time-scaled) movement in `update`, not per-frame increments, so
  the game plays the same at different frame rates.
- Keep the game playable with touch and keyboard. Any new control needs both paths.
- Preserve the accessibility hooks: the `srLive` live region for announcements
  and the reduced-motion handling.

## Git

- Develop on the branch `claude/gifted-tesla-kcin50` and push with
  `git push -u origin <branch>`. Do not push to other branches without permission.
- Do not open a pull request unless the user asks for one.
