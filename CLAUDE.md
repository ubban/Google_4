# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a single-file, Raiden-style vertical shoot-em-up
built with HTML5 Canvas and vanilla JavaScript. There is no framework, no bundler,
and no external runtime dependency.

| File         | Purpose                                              |
| ------------ | ---------------------------------------------------- |
| `index.html` | The entire game: markup, CSS (`<style>`), and JS (`<script>`) |
| `README.md`  | Minimal project readme (title only)                  |
| `CLAUDE.md`  | This file                                            |

## Running and testing

- **No build step.** Open `index.html` directly in a browser, or serve the folder
  with any static server (for example `python3 -m http.server`).
- **No test suite, linter, or package manifest exists.** Do not invent `npm`
  commands. Verify changes by playing the game in a browser. For automated
  checks, use Playwright with the pre-installed Chromium (see the environment
  notes), and load `file:///.../index.html` or a local static server.
- When a change touches gameplay, test at least: start, fire, bomb, a boss
  fight, losing all lives (game over), and reloading to confirm the best score
  persisted.

## Code layout inside `index.html`

- **CSS** (`<style>`, roughly lines 10–362): HUD pills, the glass overlay card,
  touch controls, the pause/mute/motion buttons, the boss bar, and the
  reduced-motion styles (toggled by `body.reduced-motion`).
- **Markup** (roughly lines 363–421): the `<canvas id="gameCanvas">`, HUD
  elements, the overlay with difficulty buttons (`.diffBtn`), touch controls,
  and an offscreen `#srLive` region for screen-reader announcements.
- **Script** (roughly lines 422 onward): a single IIFE with `'use strict'`.
  Everything is private to the closure; nothing is exposed on `window`.

Key sections of the script, in order:

1. **DOM references and storage keys**: the `STORAGE_*` constants use the
   prefix `skyfighter.`.
2. **Adaptive quality**: `trackPerf` averages the last 45 frame times and steps
   `quality` between 0 (full), 1 (medium), and 2 (low).
3. **Config tables**: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (sky palettes
   per stage), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES`.
4. **Audio**: `ensureAudio`, `beep`, and `noiseBurst` use the Web Audio API.
   Audio is created lazily on the first user gesture.
5. **Input**: keyboard handlers on `window`, mouse or touch steering on the
   canvas, and a virtual joystick for touch.
6. **Game state**: `resetGame`, `update(dt)`, and `draw()`. Entities are plain
   objects in arrays (bullets, enemies, power-ups, particles, and so on).
7. **Weapons and bombs**: `fireWeapon` fires either Vulcan (spread at weapon
   levels 1–3) or Laser (its own fire delay). A power-up toggles between them
   in `applyPowerUp`. Bombs are handled by `useBomb`.
8. **Bosses**: `spawnBoss`, `updateBoss`, `killBoss`, and the attack pattern
   table `BOSS_PATTERNS`. Each pattern is a function such as `fireRadial`,
   `fireHomingSeeded`, or `fireCross`.
9. **Loop**: `loop(now)` clamps `dt` to 0.05 s, runs `update` then `draw` when
   the game is running and not paused, and calls `requestAnimationFrame`.

## Game rules worth knowing

- Difficulty (`easy` / `normal` / `hard`) sets spawn rate, enemy speed, enemy
  fire chance, starting lives and bombs, and boss HP multiplier.
- Each stage needs `KILLS_PER_STAGE` (18) kills, after which a boss fight
  starts. Stage number selects the boss from `BOSSES` and the sky palette from
  `THEMES` (both wrap with modulo).
- Tanks first appear at stage 2 (`minStage`).
- Scoring uses a kill-chain multiplier that resets through `breakChain`.

## Persistence

`localStorage` keys, all prefixed `skyfighter.`:

| Key                       | Value                     |
| ------------------------- | ------------------------- |
| `skyfighter.bestScore`    | Number                    |
| `skyfighter.muted`        | `'1'` or `'0'`            |
| `skyfighter.difficulty`   | `easy`, `normal`, or `hard` |
| `skyfighter.reducedMotion`| `'1'` or `'0'` (absent means follow the OS preference) |

Changing a key name or value format will silently reset players' saved data,
so keep them stable or add a migration.

## Conventions

- Keep the game as one self-contained file unless the user asks for a split.
  Do not add dependencies or a build tool without a request.
- Use `const` and `let`, arrow functions for callbacks, and `camelCase` names.
  Constants that tune the game are `UPPER_SNAKE_CASE` or live in the config
  objects above.
- Prefer adding a config entry (for example, a new enemy in `ENEMY_TYPES` or a
  boss in `BOSSES`) over hardcoding numbers in update logic.
- Keep accessibility in mind: any new on-screen status should also be reported
  through `announce()`, and motion effects should respect `reducedMotion`.
- Keep the mobile controls working. Touch uses the joystick zone on the left and
  the FIRE and BOMB buttons on the right.

## Controls (for reference when testing)

- Mouse: move to steer, hold to fire. Keyboard: Arrow keys or WASD to move,
  Space to fire, X or Shift to bomb, P or Esc to pause.
- Touch: drag on the left to fly, tap FIRE, tap BOMB.

## Git

- Development branch for automated sessions: `claude/gifted-tesla-q3skj8`.
- Commit messages describe the change in the imperative mood. The first line is
  a short summary, and the body explains the why when it is not obvious.
