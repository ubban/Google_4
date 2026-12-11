# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a single-file browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up.

- The entire game lives in `index.html`: inline `<style>`, markup, and one IIFE `<script>` that draws everything on a `<canvas>` (2D context).
- `README.md` is a placeholder with no setup instructions.
- There is no package manager, build step, bundler, test suite, linter, or CI config. Do not add any of these unless asked.

## Running the game

Open `index.html` in a browser (double-click, or serve the folder with any static server). No install is needed.

## Repository layout

| Path | Purpose |
| --- | --- |
| `index.html` | The whole game: HTML overlay UI, CSS, and JS |
| `README.md` | Placeholder |
| `CLAUDE.md` | This file |

## Code structure of `index.html`

All JS sits in one `(function () { 'use strict'; ... })();` block. Major sections, in source order:

1. **DOM refs and constants**: element lookups, `STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`.
2. **Audio**: `ensureAudio()` lazily creates the `AudioContext`. `beep()` and `noiseBurst()` synthesize sound effects, and `sfx` holds named effects such as `uiClick` and `explodeTank`. Mute is persisted.
3. **HUD and feedback**: `renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`, `flashHit`, `flashBomb`, `announce` (writes to the `aria-live` region).
4. **Settings**: difficulty (`setDifficulty`), reduced motion (`updateMotionBtn`), and mute (`updateMuteBtn`).
5. **Layout**: `resize()` keeps a fixed 480×720 logical canvas, scaled to fit the window (capped at 1.6×).
6. **Input**: keyboard (`keys[e.code]`), touch joystick plus fire and bomb buttons (shown only on touch devices), and mouse on the canvas.
7. **Game state and logic**: `resetGame`, `update(dt)`, spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), collisions (`rectsOverlap`), scoring and combos (`addScore`, `breakChain`), weapons (`fireWeapon`, `applyPowerUp`), bombs (`useBomb`), boss patterns (`BOSS_PATTERNS` and the `fire*` helpers), and life and end-of-game (`loseLife`, `endGame`, `togglePause`).
8. **Rendering**: `draw()` plus `drawPlane`, `drawBossShip`, `drawClouds`.
9. **Main loop**: `loop(now)` clamps `dt` to 0.05 s, updates and draws only while running and not paused, and calls `trackPerf`. Start is wired to `startBtn`.

### Notable mechanics

- **Adaptive quality**: `trackPerf` watches the rolling average frame time over 45 frames. It steps `quality` down (0 full → 1 medium → 2 low) when the game runs slow, and back up when it runs fast.
- **Stages**: reaching `KILLS_PER_STAGE` (18) kills in a stage triggers a boss (spawned about 1.2 s later). Defeating the boss (`killBoss`) advances `stage` and resets `stageKills`. Enemy types unlock by `minStage`, and bosses cycle through `BOSSES` by `(stage - 1) % BOSSES.length`. The theme is chosen from `THEMES`.
- **Persistence**: `localStorage` keys are `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, and `skyfighter.reducedMotion`. Reads and writes are not wrapped in try/catch, so keep that in mind if you touch storage.
- **Reduced motion**: defaults from `prefers-reduced-motion`, can be overridden in the UI, and adds a `reduced-motion` class to `<body>`.

## Controls (for reference when editing input code)

- Move: arrow keys or WASD (also touch joystick, or mouse over the canvas).
- Fire: hold Space (also the fire button or mouse).
- Bomb: `X` or Shift (also the bomb button).
- Pause: `P` or Escape.

## Conventions

- Keep the game in one file unless the user asks for a split. Do not introduce a framework or build step.
- Preserve the existing style: 2-space indent, single quotes in JS, `const` by default, and section comments in the `// ---------- Name ----------` form.
- Game-loop code uses `dt` in seconds. Keep new time-based values frame-rate independent.
- Keep the code inside the IIFE. Do not add globals.
- Keep accessibility hooks working: `aria-live` announcements via `announce()`, and the reduced-motion path.
- Keep touch support working. The page uses `touch-action: none` and touch control elements that show only on touch devices.

## Verifying changes

There are no automated tests. Verify by:

1. Opening `index.html` in a browser and checking the browser console for errors.
2. Playing through the affected feature: start, shoot, take damage, bomb, pause, and game over.
3. For layout or input changes, checking a narrow viewport and a touch-emulated viewport.

If you add tests or tooling, document the command here.

## Git

- Development branch: `claude/gifted-tesla-yv7zbb`.
- Keep commits focused, with a short imperative subject line.
