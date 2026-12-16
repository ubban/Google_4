# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up game. The entire game is a single self-contained file, `index.html`, which holds inline CSS, inline JavaScript, and an HTML5 `<canvas>`. `README.md` is a placeholder and has no project documentation.

There is no framework, bundler, package manager, build step, or test suite. Do not add one unless the user asks.

## Repository layout

- `index.html`: the whole game (about 1,670 lines)
  - Lines ~10–362: inline `<style>` (HUD pills, overlay card, touch controls, vignette, flash, reduced-motion styles)
  - Lines ~363–421: DOM markup (canvas, HUD, overlay, touch controls, boss bar, live region)
  - Lines ~422–end: one IIFE in an inline `<script>` containing all game logic
- `README.md`: placeholder
- `CLAUDE.md`: this file

## Game architecture (inside `index.html`)

The script is wrapped in `(function () { 'use strict'; ... })()`, so nothing is exposed globally. Key sections, in source order:

- **Config tables**: `DIFFICULTIES` (easy/normal/hard: spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six sky palettes that cycle by stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses with colors and HP multipliers), and `BOSS_PATTERNS` (bullet patterns).
- **Persistence**: `localStorage` keys prefixed `skyfighter.` for best score, mute, difficulty, and reduced motion. Every access should stay tolerant of storage being unavailable.
- **Audio**: a lazily created `AudioContext` (`ensureAudio`) and synthesized sound effects (`beep`, `noiseBurst`). No audio files.
- **Rendering**: `draw()` runs on a `<canvas>` sized by `resize()` against a `BASE_W × BASE_H` (480×720) logical space. Planes and bosses are drawn procedurally (`drawPlane`, `drawBossShip`). Clouds are parallax layers (`drawClouds`).
- **Update loop**: `loop(now)` uses `requestAnimationFrame`, clamps `dt` to 0.05 s, calls `update(dt)` and `draw()` while running and not paused. `update` handles spawning, collisions (`rectsOverlap`), power-ups, the weapon, the boss, and bombs.
- **Adaptive quality**: `trackPerf` samples the frame time over 45 frames and steps a `quality` level up or down.
- **Input**: keyboard (`keys` map on `e.code`), mouse/touch through `canvasPointFromEvent`, and a virtual joystick plus fire and bomb buttons for touch devices.
- **Accessibility**: an `aria-live` region (`announce`), a reduced-motion toggle that also honors `prefers-reduced-motion`, and a `#vignette` for low-health feedback.

### Controls

| Action | Keyboard |
| --- | --- |
| Move | Arrow keys / WASD |
| Fire | Hold Space (mouse: move to steer, hold click to fire) |
| Smart bomb | X or Shift |
| Pause | P or Escape |

Touch devices show `#touchControls` (joystick, fire, bomb).

## Conventions

- Keep the game as one self-contained HTML file unless the user asks for a split. Keep CSS and JS inline.
- Keep the code style of the existing file: two-space indentation, `'use strict'`, `const` by default, single quotes in JS, and the existing naming (`camelCase` functions, `UPPER_SNAKE` constants, `STORAGE_*` keys).
- Keep all game state inside the IIFE. Do not add globals.
- Preserve the logical resolution (`BASE_W` / `BASE_H`) when changing rendering or hitboxes.
- Any new storage key must use the `skyfighter.` prefix and must work when `localStorage` is unavailable or throws.
- Any new user-facing status text should go through `announce()` so screen readers get it.
- Respect `reducedMotion` when adding screen shake, flashes, or other motion effects.
- Do not introduce external network dependencies, CDN scripts, or remote fonts. The game currently runs fully offline.

## Working on this repo

- **Run it**: open `index.html` in a browser. No server is required. Pressing Start or the Space bar is needed to begin, because audio requires a user gesture.
- **Verify changes**: there are no automated tests or linters. Verify by loading the page in a browser and playing the affected path (for example, a boss fight, a bomb, or a difficulty change). Check the browser console for errors. For visual or layout changes, check both desktop and a narrow phone-sized viewport.
- **Syntax check**: `node --check` cannot read the file directly because the JS is embedded in HTML. To check syntax, extract the `<script>` block first, for example with `sed -n '/<script>/,/<\/script>/p' index.html | sed '1d;$d' > <scratch>/check.js && node --check <scratch>/check.js`, where `<scratch>` is the session scratchpad directory. Do not write scratch files to `/tmp` unless the user asks.
- **Git**: the development branch for this work is `claude/gifted-tesla-jt3s21`. Do not push to other branches without permission. Do not open pull requests unless the user asks.

## Known gaps

- `README.md` is a placeholder. Update it only if the user asks.
- No tests, linting, or CI exist.
- The file is large, so prefer targeted edits over rewriting it.
