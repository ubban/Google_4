# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a single-page browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. Everything lives in one file, `index.html` (inline CSS, inline JavaScript, one `<canvas>`). There is no build step, no package manager, no framework, and no test suite.

Files:
- `index.html` — the entire game.
- `README.md` — placeholder title only.
- `CLAUDE.md` — this file.

## Running and checking changes

- Open `index.html` directly in a browser, or serve the folder with any static server (for example `python3 -m http.server`).
- There are no build, lint, or test commands. Verify changes by loading the page and playing it, including the touch controls if the change touches input.
- Use the browser to check both desktop (keyboard/mouse) and narrow/touch layouts when UI or input code changes.

## Code layout inside `index.html`

- **Markup and styles** (top of file, `<style>` block): HUD, overlay/menus, touch controls, and a `#container` that centers the canvas. The canvas is fixed at `BASE_W = 480` × `BASE_H = 720` and scaled to fit by `resize()`.
- **Script**: one IIFE with `'use strict'`. Sections, roughly in order:
  - DOM lookups (`const xxxEl = document.getElementById(...)`).
  - Persistence keys and settings (`STORAGE_*`, `localStorage`).
  - Audio: `ensureAudio()`, `beep()`, `noiseBurst()`, panned by `panFor()`. Audio is created lazily on the first user gesture.
  - Tuning tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`, and `BOSS_PATTERNS`.
  - Input: keyboard (`keys[e.code]`), mouse steering toward the pointer, and touch joystick plus fire/bomb buttons.
  - Game state: `player`, enemy/bullet/explosion arrays, `stage`, `kills`, `frame`, `spawnTimer`.
  - `resetGame()`, `spawnEnemy()`, `spawnBoss()`, `useBomb()`, `update(dt)`, `updateBoss(dt)`, `draw()`, and the rendering helpers.
  - `loop(now)`: a `requestAnimationFrame` loop. `dt` is clamped to 0.05 s. `update` runs only when the game is running and not paused.

## Gameplay facts to keep in mind

- Difficulty (`easy` / `normal` / `hard`) sets spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier. The choice is persisted.
- After `KILLS_PER_STAGE` (18) kills in a stage, a boss spawns. Defeating it advances `stage` and announces the next stage's theme. Themes come from `THEMES` (cycled); bosses from `BOSSES` at `(stage - 1) % BOSSES.length`.
- Enemy types: `grunt`, `interceptor` (fast, weaving), and `tank` (multi-hit, from stage 2).
- Weapon pickups first raise weapon `level` (1 → 3). At level 3, the next pickup switches between `vulcan` and `laser` and resets level to 1. Fire delay is 0.15 s for vulcan, 0.1 s for laser.
- Smart bombs clear enemy bullets and damage enemies on screen; the count comes from difficulty.
- Score has a combo multiplier (`mult`); the best score is stored in `localStorage`.

## Conventions

- Keep the game self-contained in `index.html` unless there is a clear reason to split it. If it is split, update this file's layout section.
- Do not add external dependencies or CDN scripts without a reason; the game currently runs offline from a single file.
- Keep tuning values in the existing tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding them in logic.
- Respect the accessibility settings already present: reduced-motion toggle (`skyfighter.reducedMotion`), mute toggle, and the `aria-live` announcer (`announce()`). New visual effects like screen shake or flashes should honor reduced motion.
- Keep touch support working: the game sets `touch-action: none` and uses dedicated touch controls. Test any input change on a touch-sized viewport.
- `localStorage` reads and writes are currently not wrapped in try/catch (see the top-level `let bestScore`, `muted`, and `difficulty` initializers). New storage code should wrap access so the game still works when storage is unavailable, such as in private browsing.
- Match the existing code style: 2-space indentation, single quotes in JS, `const`/`let`, arrow functions for callbacks.

## Git

- Development branch for this session: `claude/gifted-tesla-twxoh1`. Do not push to other branches without explicit permission.
- Commit messages: short imperative subject; describe gameplay or UI effect in the body when non-obvious.
