# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser as a single-page HTML5 canvas app.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS, and JavaScript in one file (~1,700 lines). |
| `README.md` | Minimal placeholder; currently just the title. |
| `CLAUDE.md` | This file. |

There is no build step, package manager, test suite, or linter configuration. Nothing needs to be installed.

## Running the game

- Open `index.html` directly in a browser, or serve the directory with any static server, for example `python3 -m http.server 8000` and then visit `http://localhost:8000/`.
- No network access is required. Everything is inline; the only external resource is a data-URI favicon.

## Architecture of `index.html`

The file is organized top to bottom as:

1. **`<style>`**: dark-only theme (`color-scheme: dark`), full-viewport flex layout, HUD pills, glassmorphic overlay card, touch-control layout, and a `body.reduced-motion` class that disables animations.
2. **`<body>`**: the `<canvas id="gameCanvas">`, HUD elements (score, best, multiplier, weapon, hearts, bombs, boss bar), the start/pause/game-over overlay, the touch controls (joystick zone, FIRE, BOMB), and an `aria-live` region (`#srLive`) used by `announce()`.
3. **One IIFE `<script>`** (`'use strict'`) containing all game logic. Major sections, roughly in order:
   - DOM lookups and `STORAGE_*` keys (`localStorage` namespace `skyfighter.*`).
   - Adaptive performance: `trackPerf()` lowers the `quality` level (0 full, 1 medium, 2 low) when frame time is high.
   - Tuning tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (sky palettes per stage), `ENEMY_TYPES`, `BOSSES`.
   - Audio: `ensureAudio()`, `beep()`, `noiseBurst()`. Audio is created lazily on the first user gesture.
   - Input: keyboard (`keys` map keyed by `e.code`), mouse, a virtual joystick and buttons for touch, and a `resize()` that fits a fixed `BASE_W × BASE_H` (480 × 720) logical canvas into the window.
   - Game state and entities: `resetGame()`, `spawnEnemy()`, `spawnBoss()`, `maybeSpawnPowerUp()`, `spawnExplosion()`.
   - Scoring and combo: `addScore()`, `breakChain()`.
   - Weapons and bombs: `fireWeapon()`, `useBomb()`, `applyPowerUp()`.
   - Boss patterns: `BOSS_PATTERNS` and helpers such as `fireRadial`, `fireAimedSpread`, `fireSpiralBurst`, `fireHomingSeeded`. `updateBoss()` and `killBoss()` drive the boss fight.
   - Lifecycle: `loseLife()`, `endGame()`, `togglePause()`.
   - Rendering: `drawPlane()`, `drawBossShip()`, `drawClouds()`, `draw()`.
   - `update(dt)` advances the simulation. `loop(now)` runs on `requestAnimationFrame` and clamps `dt` to 50 ms.

The game loop is a classic fixed-structure `update` then `draw` per frame. Entities are plain objects in arrays, and collision uses axis-aligned `rectsOverlap()`.

## Conventions

- **Keep it a single file.** The project is deliberately self-contained. Do not split out a bundler, framework, or separate asset pipeline unless the user asks for it.
- **Tune through the tables.** Balance changes (enemy stats, difficulty multipliers, boss HP, stage palettes) belong in the constant tables near the top of the script rather than inline in logic.
- **Persist only through the `skyfighter.*` keys.** New saved settings should follow the same `STORAGE_*` pattern and be read defensively, since `localStorage` may be unavailable.
- **Respect accessibility hooks.** Reduced-motion is honored both from the OS preference and an in-game toggle. Announce important state changes through `announce()`, and keep the HUD readable at phone widths.
- **Support both desktop and touch.** Any new control needs keyboard or mouse input and a touch path. Touch handlers use `{ passive: false }` with `preventDefault()` where needed.
- **Keep the frame loop cheap.** Use `quality` to reduce effects rather than adding per-frame allocations in hot paths such as `update()` and `draw()`.

## Controls (for reference when editing input code)

- Mouse: move to steer, click to fire.
- Keyboard: arrows or WASD to move, Space to fire, X or Shift to drop a bomb, P or Esc to pause.
- Touch: drag in the left zone to fly, tap FIRE, tap BOMB.

## Making changes

- Read the relevant section of `index.html` before editing. The file is large, so search for the function or constant name rather than reading it all.
- Verify gameplay changes by loading the page in a browser and playing through at least one stage, including a boss fight, since many systems interact there.
- Check both desktop and a narrow phone-sized viewport when touching layout or HUD CSS.
- There are no automated tests, so describe what you verified manually in commit messages or summaries.

## Git

- Develop on the branch assigned for the session. Do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
