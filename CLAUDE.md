# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. The whole game is one self-contained file, `index.html` (inline CSS and JavaScript, HTML5 `<canvas>` rendering, Web Audio sound effects). `README.md` is a stub.

There is no build system, package manager, bundler, test suite, or linter. Nothing needs to be installed.

## Repository layout

- `index.html`: the complete game (markup, styles, and one IIFE script).
- `README.md`: minimal project title.
- `CLAUDE.md`: this file.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser, ideally at both desktop and phone-sized viewports, since touch controls and the responsive canvas are part of the game.
- Before committing, check that the script still parses, for example by extracting the `<script>` block and running `node --check`.

## Code structure inside `index.html`

The script is one IIFE with `'use strict'`. The rough order of sections is:

1. **DOM references**: `const` lookups by element id. Keep new element ids in sync with the markup.
2. **Storage keys**: `skyfighter.*` keys in `localStorage` for best score, mute, difficulty, and reduced motion. All reads and writes must tolerate storage being unavailable.
3. **Config tables**: `DIFFICULTIES` (easy/normal/hard), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, and `BOSSES`. Tune gameplay here before changing logic.
4. **Audio**: a lazily created `AudioContext` (`ensureAudio`) and helpers `beep` and `noiseBurst`. Audio starts only after a user gesture.
5. **Adaptive quality**: `trackPerf` watches frame times and steps a `quality` level (0 to 2) up or down.
6. **Input**: keyboard state in `keys` (by `KeyboardEvent.code`), mouse and touch steering, a virtual joystick, and on-screen FIRE and BOMB buttons.
7. **Game state and update**: `resetGame`, `update(dt)`, weapons (`fireWeapon`, with three power levels), bombs (`useBomb`), power-ups (`applyPowerUp`), scoring with a kill-chain multiplier (`addScore`, `breakChain`), and life loss (`loseLife`, `endGame`).
8. **Bosses**: `BOSS_PATTERNS` are bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring). `updateBoss` and `killBoss` drive them.
9. **Rendering**: `draw()` and helpers (`drawPlane`, `drawBossShip`, `drawClouds`). Canvas size is fixed at `BASE_W` x `BASE_H` (480 x 720) and scaled by `resize()`.
10. **Main loop**: `loop(now)` clamps `dt` to 0.05 s, updates only while `running && !paused`, and draws each frame.

## Controls (keep the hint text in sync)

- Keyboard: arrows or WASD to move, Space to fire, X or Shift for a bomb, P or Escape to pause.
- Mouse: move to steer, click to fire.
- Touch: drag left to fly, tap FIRE, tap BOMB.

The control hint lives in `#controlsHint`. Update it whenever a binding changes.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split it. Do not add a build step or dependencies without asking.
- Use plain ES2015+ JavaScript that runs in current evergreen browsers, with no transpilation.
- Keep the existing style: 2-space indentation, single quotes in JavaScript, `const` by default, and small named functions grouped under the section comments.
- Respect `reducedMotion` for any new screen shake, flash, or particle effect, and keep sound behind the `muted` check.
- Preserve accessibility hooks: the `srLive` live region is used for announcements through `announce()`.
- Do not change the `skyfighter.*` storage key names. Changing them would reset players' saved best scores and settings.

## Git

- Development happens on `claude/gifted-tesla-o4eltd`. Do not push to other branches without explicit permission.
- Do not open a pull request unless asked.
