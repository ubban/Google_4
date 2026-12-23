# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its main deliverable is **Sky Fighter**, a
Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas game.

- `index.html` — the entire game: markup, CSS (`<style>`, starting around line 10),
  and JavaScript (`<script>`, starting around line 422, wrapped in an IIFE with
  `'use strict'`).
- `README.md` — minimal project readme.

There is no build step, no package manager, no bundler, and no test suite. Open
`index.html` directly in a browser, or serve the directory with any static server.

## Working in this repo

- Keep the game as a single self-contained file unless the user asks for a split.
  Do not introduce npm dependencies, frameworks, or a build pipeline without asking.
- Use only browser-native APIs (canvas 2D, Web Audio, `localStorage`, `matchMedia`).
  External network resources should not be added.
- Preserve the existing code style: 2-space indentation, `const`/`let`, single quotes
  in JS, and helper functions grouped by section (audio, HUD, input, gameplay, drawing).
- When editing, prefer small, targeted `Edit` changes over rewriting the whole file.
  The file is about 1,670 lines; read the relevant section before changing it.

## Game architecture (index.html)

- **DOM lookups** are collected at the top of the script (`canvas`, `overlay`, HUD
  elements, touch controls, buttons). Add new element references there.
- **Persistence** uses `localStorage` under the `skyfighter.*` prefix:
  `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`,
  `skyfighter.reducedMotion`. Keep this prefix for any new keys.
- **Difficulty** lives in the `DIFFICULTIES` table (`easy` / `normal` / `hard`) with
  spawn rates, enemy speed, shot chance, starting lives and bombs, and boss HP
  multiplier. Tune balance there rather than in gameplay code.
- **Stages and bosses**: `KILLS_PER_STAGE` controls wave progression, `THEMES` sets
  per-stage sky palettes, `ENEMY_TYPES` defines `grunt`, `interceptor`, and `tank`
  (with `minStage` gating), and `BOSSES` lists the six stage bosses. Boss attack
  patterns are the `fire*` helpers and the `BOSS_PATTERNS` array.
- **Main loop**: `update(dt)` handles simulation, `draw()` renders, and `loop(now)`
  drives both via `requestAnimationFrame`. `resetGame()` restores initial state.
- **Adaptive quality**: `trackPerf` samples frame times and steps a `quality` level
  (0 full, 1 medium, 2 low) when frame time drifts. Visual effects should respect it.
- **Reduced motion**: the `reducedMotion` flag (user toggle, defaulting to the
  `prefers-reduced-motion` media query) should gate screen shake and other
  non-essential motion. Respect it in any new effect.
- **Audio**: `ensureAudio()` lazily creates the `AudioContext` on first user gesture.
  Use the `beep` / `noiseBurst` helpers and the `sfx` table; honor `muted`.
- **Input**: keyboard (arrows/WASD, Space to fire, X or Shift for bomb, P or Esc to
  pause), mouse (move to steer, click to fire), and touch (left joystick zone, FIRE
  and BOMB buttons). Keyboard and joystick input take priority when active.
- **Accessibility**: status changes go through `announce()` into the `srLive`
  live region. Keep that in mind when adding messages.

## Conventions for changes

- Test in a real browser after gameplay or UI changes. Check desktop (keyboard and
  mouse) and, where practical, a touch-sized viewport. Verify pause, game over, and
  best-score persistence still work.
- Keep the canvas logical size at `BASE_W` × `BASE_H` (480 × 720); `resize()` scales
  it to the window.
- Do not commit secrets or API keys. None are expected in this project.

## Git

- Development branch for Claude-driven work: `claude/gifted-tesla-ok4o12`.
- Commit messages should be short and imperative, with a body for larger changes.
- Do not open pull requests unless the user explicitly asks.
