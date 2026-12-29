# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A small, dependency-free browser game, **Sky Fighter** (a Raiden-style vertical shoot-'em-up), in a single file:

- `index.html` (~1,670 lines) — all markup, CSS, and JavaScript. No build step, no framework, no package manager.
- `README.md` — minimal project stub.

There is no test suite, linter, or CI configured. To run the game, open `index.html` in a browser (or serve the directory with any static server).

## Layout of `index.html`

| Section | Approx. lines | Contents |
|---|---|---|
| `<head>` / `<style>` | 1–361 | Inline CSS: HUD, overlay, touch controls, reduced-motion styles. Favicon is an inline SVG data URI. |
| Markup | 362–420 | `#container`, `<canvas id="gameCanvas">`, HUD (`#hud`), boss bar, top bar buttons, touch controls, start/pause overlay (`#overlay`). |
| `<script>` | 422–1667 | One IIFE (`'use strict'`) containing all game logic. |

Inside the IIFE, the main pieces are:

- **Config constants** — `DIFFICULTIES` (easy/normal/hard: spawn rate, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six background palettes cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses), `BOSS_PATTERNS` (bullet patterns).
- **Audio** — `ensureAudio()`, `beep()`, `noiseBurst()`, and a named `sfx` set. Audio is created lazily on first user gesture.
- **Adaptive quality** — `trackPerf()` steps a `quality` level (0–2) based on a rolling frame-time average.
- **Input** — keyboard (arrows/WASD to move, Space to fire, X or Shift for bomb, P or Esc to pause), mouse (move to steer, click to fire), and touch (virtual joystick on the left, FIRE and BOMB buttons on the right). Touch controls are enabled only when a touch device is detected.
- **Game state** — `resetGame()`, `update(dt)`, `draw()`, `loop(now)`. `update` handles movement, firing, spawning, collisions, power-ups, and boss phases; `draw` renders the scene. `loop` caps `dt` at 50 ms and runs update/draw only when `running && !paused`.
- **Weapons and power-ups** — `fireWeapon()`, `applyPowerUp()` (types: `life`, `bomb`, `weapon`), `useBomb()`.
- **Bosses** — `spawnBoss()`, `updateBoss()`, `killBoss()`, `drawBossShip()`.
- **Persistence** — `localStorage` keys prefixed `skyfighter.`: `bestScore`, `muted`, `difficulty`, `reducedMotion`.

Bootstrap is the `startBtn` click handler at the bottom of the IIFE, followed by `requestAnimationFrame(loop)`.

## Conventions

- **Keep it a single file.** Don't split the game into modules or add a bundler unless the user asks. Everything lives in `index.html`.
- **No dependencies.** Don't add npm packages, CDN scripts, or external fonts/assets without explicit approval.
- **Canvas is fixed at 480×720** (`BASE_W`/`BASE_H`) and scaled for display in `resize()`. Keep game coordinates in that space.
- **Frame-rate independence.** Game logic uses `dt` (seconds). New timers, speeds, and cooldowns should be expressed per second and multiplied by `dt`.
- **Styling:** Use the existing CSS classes and the `reduced-motion` body class. New visual effects that shake or flash should respect `reducedMotion`.
- **Accessibility:** Announce important state changes through `announce()` (the `#srLive` region). Keep the `aria` and `title` attributes on buttons.
- **Storage keys** use the `skyfighter.` prefix. Add new persisted settings as new constants alongside the existing `STORAGE_*` ones.
- **Naming:** Follow the existing style: `camelCase` for functions and variables, `UPPER_SNAKE_CASE` for config constants, and two-space indentation.

## Working in this repo

- Default branch for this work: `claude/gifted-tesla-yhbv5j`. Push there unless told otherwise.
- Before editing, read the relevant section of `index.html` — the file is large and the game loop's state is shared across many functions.
- Verify changes by loading the game in a browser (desktop and, where touch matters, a touch-emulated viewport). There are no automated tests, so describe what you checked manually.
- Don't commit generated or scratch files. The repo currently holds only `README.md`, `index.html`, and this file.
