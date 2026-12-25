# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a single-page browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. There is no build step, package manager, test suite, or backend.

Files:

- `index.html` (~1,670 lines) — the entire game: markup, CSS in one `<style>` block, and JavaScript in one `<script>` block wrapped in an IIFE (`'use strict'`).
- `README.md` — a one-line placeholder title.
- `.git` — the repo; development branch is `claude/gifted-tesla-rzfv77`.

## Running it

Open `index.html` directly in a browser, or serve the folder with any static server (for example `python3 -m http.server` from the repo root) and visit it. No install step is needed.

Because there is no test runner or linter, verify changes by playing the game in a browser (desktop and, if touch code changed, a mobile viewport) and checking the browser console for errors.

## Layout of `index.html`

- **Markup** (~lines 362–420): `#container` holds `#gameCanvas`, the HUD (`#hud`, `#score`, `#best`, `#mult`, `#weaponName`, `#weaponLvl`, `#hearts`, `#bombs`), the boss bar (`#bossBarWrap`), combo and stage popups, touch controls (`#touchControls`, `#fireBtn`, `#bombBtn`), and the start/pause overlay (`#overlay`, `#startBtn`, difficulty buttons `.diffBtn`).
- **Config constants** (~lines 463–527): `STORAGE_*` localStorage keys, `DIFFICULTIES` (spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six stage skies that rotate per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, each with colors and an `hpMul`).
- **Audio** (~lines 545–680): a Web Audio synth. `ensureAudio()` must run from a user gesture; `beep()` and `noiseBurst()` build all sound effects. No audio files are loaded.
- **Input** (~lines 769–870): keyboard (`keys[e.code]`), a touch joystick, fire and bomb buttons, and mouse steering and firing on the canvas.
- **Game state and logic**: `resetGame()` (~875), `update(dt)` (~1148) for the frame simulation, `fireWeapon()` (~1124), `applyPowerUp()` (~1304), boss attack patterns in `BOSS_PATTERNS` (~1372) with `updateBoss()` (~1411), `loseLife()`, `endGame()`, `togglePause()`.
- **Rendering**: `draw()` (~1520) draws everything onto the canvas; `drawPlane()`, `drawBossShip()`, `drawClouds()` are helpers.
- **Loop**: `loop(now)` (~1640) caps `dt` at 0.05 s, calls `trackPerf()`, then `update` and `draw` while running and not paused. `requestAnimationFrame` drives it.

## Game rules worth knowing

- **Controls**: mouse move to steer and click to fire; Arrows/WASD move; Space fires; X or Shift drops a bomb; P or Escape pauses. Touch: drag left to fly, tap FIRE, tap BOMB.
- **Difficulty** (`easy`, `normal`, `hard`) changes lives, bombs, spawn rate, enemy speed, and boss HP.
- **Power-ups** drop from destroyed enemies: life (6%), bomb (8%), weapon (20%). A weapon pick-up raises the weapon level to 3, then switches between `vulcan` and `laser` and resets to level 1.
- **Scoring**: enemies award base points scaled by a chain multiplier (`addScore`, `breakChain`).
- **Adaptive quality**: `trackPerf()` lowers a `quality` level when frame time is high, and raises it again when frames are fast.
- **Reduced motion**: respects `prefers-reduced-motion` on first load. The user can toggle it with the motion button, which stores `skyfighter.reducedMotion`. When it is on, screen shake and flashes are suppressed or shortened.

## Persistence

All persistence is `localStorage`, under these keys:

| Key | Meaning |
| --- | --- |
| `skyfighter.bestScore` | High score |
| `skyfighter.muted` | `'1'` when sound is muted |
| `skyfighter.difficulty` | Selected difficulty name |
| `skyfighter.reducedMotion` | `'1'` / `'0'`; absent means follow the OS preference |

Keep these key names stable. Changing them silently wipes player data.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split it. Do not add a build system, framework, or bundler without asking.
- Stay inside the existing IIFE and its naming style: `camelCase` functions, `UPPER_SNAKE` constants, DOM refs with `getElementById` at the top of the script.
- Game tuning values live in the constants block (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) — change numbers there rather than inline.
- Use `announce()` for screen-reader messages on state changes, and keep the `aria-*` and `sr-only` elements intact.
- Any new sound goes through `beep()` or `noiseBurst()` and should respect `muted`.
- Any new visual shake, flash, or particle burst should check `reducedMotion`.
- Keep `update` and `draw` separate: state changes go in `update`, canvas calls go in `draw`.

## Git

- Develop on `claude/gifted-tesla-rzfv77`. Do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
