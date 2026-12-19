# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-em-up built as a single self-contained HTML5 canvas page.

## Layout

| Path        | Purpose                                                                 |
|-------------|-------------------------------------------------------------------------|
| `index.html`| The entire game: markup (`<body>` HUD/overlays), CSS (`<style>`), and JS (`<script>`). |
| `README.md` | Minimal project README (title only).                                    |
| `CLAUDE.md` | This file.                                                              |

There is no build step, no package manager, no bundler, no framework, and no test suite.
Do not introduce any of these unless the user asks for them.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server
(e.g. `python3 -m http.server`). No install is required.

## Architecture of `index.html`

The JS is one IIFE (`(function () { 'use strict'; ... })();`) with no globals. Major sections,
in file order:

- **DOM refs and constants**: element lookups, `STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE`,
  `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`.
- **Persistence**: `localStorage` keys prefixed `skyfighter.` store best score, mute, difficulty,
  and reduced-motion. Every access must stay wrapped so the game still works if storage is unavailable.
- **Audio**: a lazily created `AudioContext` (`ensureAudio`) and synthesized SFX (`beep`,
  `noiseBurst`, `sfx.*`). Nothing is loaded from disk. Audio starts only after a user gesture.
- **HUD / feedback**: hearts and bombs rendering, combo pops, stage banner, screen shake, hit flash,
  vignette, and `announce()` for screen-reader text via the `srLive` region.
- **Difficulty and layout**: `setDifficulty()`, and `resize()` scales a fixed `BASE_W × BASE_H`
  (480 × 720) logical canvas to the viewport.
- **Input**: keyboard (`keys[]`, plus Space to fire, X/Shift for bomb, P/Esc to pause), mouse
  (steer and fire on the canvas), and touch (left-side virtual joystick, FIRE and BOMB buttons).
- **Game state**: `resetGame()` initializes everything. `update(dt)` advances the simulation.
  `draw()` renders. `loop(now)` drives both via `requestAnimationFrame`, with `dt` capped at 0.05s.
- **Weapons and bombs**: `fireWeapon()` (Vulcan/Laser, 3 power levels), `useBomb()` (clears the
  screen and damages bosses), `applyPowerUp()`.
- **Enemies and bosses**: `spawnEnemy()`, `spawnBoss()`, and `BOSS_PATTERNS` (radial, aimed spread,
  columns, spiral, cross, homing, double ring). `updateBoss()` and `killBoss()` handle the boss fight.
- **Lifecycle**: `loseLife()`, `endGame()`, `togglePause()`.

Game flow: a stage is a set of waves; after `KILLS_PER_STAGE` kills a boss fight begins, and the
next stage uses the next `THEMES` entry.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not add external
  script or CSS dependencies. The page is meant to work offline from a single file.
- Keep the code style already in the file: 2-space indent, `const`/`let`, arrow callbacks,
  `'use strict'`, and no semicolon-free style.
- Game tuning lives in the constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`,
  `BOSS_PATTERNS`). Prefer changing those over hard-coding numbers in the update loop.
- Time-based movement should use `dt` (seconds), not frame counts.
- Respect the existing accessibility work: `prefers-reduced-motion` handling, the `reducedMotion`
  toggle, `aria` labels, and the `srLive` announcements. New visual effects should honor
  `reducedMotion` (for example, skip screen shake).
- Mobile matters: any new control needs a touch path as well as keyboard and mouse.

## Verifying changes

There are no automated tests. After changing game code, verify by loading `index.html` in a
browser and checking the affected behavior: start, fire, bomb, pause, lose a life, game over,
and best-score persistence across reloads. For layout changes, check both desktop and a narrow
(phone-width) viewport.

## Git

- Develop on the branch the session was started on (currently `claude/gifted-tesla-1hitgi`).
- Do not push to `main` without explicit permission.
- Commit messages describe the gameplay or code change in the imperative mood, with a short body
  when the change is non-trivial.
