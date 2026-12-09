# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs entirely in the browser. It is a single self-contained file:

- `index.html` — all markup, CSS (`<style>`, roughly lines 10–362), and game logic (one inline `<script>` IIFE, roughly lines 422–1668). There is no build step, no bundler, no package manager, and no external dependencies.
- `README.md` — minimal placeholder; no setup instructions.

There are no tests, linters, or CI configured in the repo.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

Because there is no build, a change is verified by reloading the page. Check both desktop (keyboard) and touch layouts when changing input or HUD code.

## Code structure inside `index.html`

The script is wrapped in a single `(function () { 'use strict'; ... })();` IIFE. Sections, in file order, are marked with `// ---------- Name ----------` comments:

- **DOM references** — `getElementById` lookups at the top of the IIFE.
- **Storage keys** — `STORAGE_*` constants prefixed `skyfighter.` (best score, mute, difficulty, reduced motion).
- **Adaptive performance** — `trackPerf` lowers a `quality` level (0–2) when frame time is poor.
- **Tuning data** — `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`. Most balance changes belong here rather than in logic.
- **Audio** — `ensureAudio`, `beep`, `noiseBurst`, and an `sfx` object built on the Web Audio API. Audio is created lazily on first user gesture.
- **HUD helpers** — hearts, bombs, combo pop, stage banner, screen shake, flash effects.
- **Canvas sizing** — fixed logical size `BASE_W × BASE_H` (480 × 720), scaled to the window by `resize()`.
- **Input** — keyboard (`keys` map keyed by `e.code`), a virtual joystick and fire/bomb buttons for touch, and pointer helpers.
- **Game state** — `resetGame()`, the main `update(dt)` step, weapon firing (`fireWeapon`), power-ups, bomb (`useBomb`).
- **Bosses** — `spawnBoss`, `BOSS_PATTERNS` (bullet pattern functions such as `fireRadial`, `fireSpiralBurst`, `fireHomingSeeded`), `updateBoss`, `killBoss`.
- **Rendering** — `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()`.
- **Main loop** — `loop(now)` clamps `dt` to 50 ms, then calls `update` and `draw` only when running and not paused.

Entry points for the player are the `startBtn` click handler, the `keydown`/`keyup` listeners, and the `diffButtons` click handlers.

## Controls (for reference when testing)

- Move: arrow keys or WASD
- Fire: Space (hold), or the touch fire button
- Bomb: X or Shift, or the touch bomb button
- Pause: P or Escape

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not introduce a build tool, framework, or npm dependency without asking.
- Keep the code style of the surrounding file: 2-space indentation, single quotes in JS, `const`/`let`, arrow functions for callbacks, and section headers in the `// ---------- Name ----------` format.
- Game-balance numbers live in the tuning data objects listed above. Prefer changing those over hard-coding values in logic.
- Persist player settings only through the `skyfighter.*` localStorage keys and wrap any new storage use so the game still works when storage is unavailable.
- Respect the reduced-motion setting: new screen shake, flash, or animation effects should check `reducedMotion` and the `reduced-motion` body class.
- Keep the layout usable on phones: the canvas scales to the viewport, and touch controls appear only on touch-capable devices (`.enabled` class).
- Accessibility text for announcements goes through `announce()`, which writes to the `srLive` live region.

## Git workflow

- Default development branch for automated work: `claude/gifted-tesla-53l2ih`. Do not push to other branches without explicit permission.
- Commit messages should be short and imperative, describing the gameplay or code change (see `git log` for the existing style).
- Do not create pull requests unless explicitly asked.
