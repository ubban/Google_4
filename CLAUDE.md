# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a small, dependency-free static web project. Its main deliverable is
**Sky Fighter**, a Raiden-style vertical shoot-em-up that runs in the browser as a
single HTML5 `<canvas>` page.

- `index.html` (~1,670 lines): the entire game. Markup, CSS, and JavaScript live in one file.
- `README.md`: a minimal title stub. It has no setup or run instructions yet.

There is no build step, no package manager, no test suite, and no linter configured.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/
```

## Code layout inside `index.html`

- `<style>` (lines 10–359): HUD, overlay card, touch controls, and the
  `.reduced-motion` class, which the JS toggles on `<body>`.
- `<body>` markup (about lines 363–421): `#gameCanvas`, the overlay, the HUD elements,
  and the touch controls (`#moveZone`, `#fireBtn`, `#bombBtn`).
- `<script>` (about lines 422–1667): one IIFE with `'use strict'`. Its sections, in order:
  - **DOM refs and storage keys** (`STORAGE_*` use the `skyfighter.*` prefix).
  - **Config tables**: `DIFFICULTIES`, `THEMES` (stage backgrounds), `ENEMY_TYPES`, `BOSSES`.
  - **Audio**: `ensureAudio`, `beep`, `noiseBurst`. Audio is synthesized with the Web Audio API. No audio files are used.
  - **Input**: keyboard handlers, joystick and touch handlers, and pointer mapping.
  - **Game state**: `resetGame`, `update(dt)`, spawning, collisions, weapons, power-ups.
  - **Boss patterns**: `BOSS_PATTERNS` and the `fire*` helpers.
  - **Rendering**: `draw()` and the `draw*` helpers. Rendering uses canvas 2D only.
  - **Loop**: `loop(now)` drives `requestAnimationFrame`. It clamps `dt` to 50 ms.

## Conventions

- **Keep the single-file structure** unless the user asks for a split. Do not add a
  build tool, bundler, framework, or npm dependency without explicit approval.
- **Vanilla JS only**: ES2015+ features such as `const`/`let`, arrow functions, and template strings.
  Match the existing style: two-space indentation, single quotes, semicolons, and
  `// ---------- Section ----------` banner comments.
- **Tune gameplay through the config tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`,
  `THEMES`, `KILLS_PER_STAGE`) instead of hard-coding magic numbers in update logic.
- **Frame-rate independence**: game logic should multiply by `dt` (seconds). Do not assume 60 fps.
- **Adaptive quality**: `trackPerf` lowers the `quality` level (0 full, 1 medium, 2 low) when frames
  run slow. New expensive visual effects should respect `quality` and `reducedMotion`.
- **Accessibility**: announce important state changes through `announce()` (the `#srLive` region).
  Respect `prefers-reduced-motion` and the in-game reduced-motion toggle.
- **Persistence**: use `localStorage` only through the existing `skyfighter.*` keys. Wrap new
  storage access so the game still works when storage is unavailable (private mode, blocked site data).
- **Touch and desktop parity**: any new control needs both a keyboard binding and a touch
  equivalent. Touch listeners call `preventDefault` with `{ passive: false }`.

## Controls (for reference when changing input)

- Move: arrow keys or WASD (`keys[e.code]`). On touch devices, the left-side joystick.
- Fire: hold Space. On touch devices, the fire button.
- Bomb: `X` or Shift. On touch devices, the bomb button.
- Pause: `P` or `Escape`.

## Verifying changes

There is no automated test suite. After editing the game:

1. Open `index.html` in a browser (or use the `run` skill / Playwright) and confirm it loads with no console errors.
2. Play through start, a few kills, a power-up pickup, a bomb, pause/resume, and game over.
3. Check the difficulty and mute/reduced-motion toggles, and confirm the best score persists after reload.
4. For layout changes, check both a desktop viewport and a phone-width viewport (the page scales to the canvas via `resize()`).

## Git

- Development branch for this session: `claude/gifted-tesla-3suxym`. Do not push to other branches without permission.
- Commit messages follow the existing history style: a short imperative summary line, then optional bullet details.
- Do not open pull requests unless the user explicitly asks.
