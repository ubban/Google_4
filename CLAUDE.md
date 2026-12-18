# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a single-file, browser-based vertical shoot-'em-up in the style of Raiden.

- `index.html` — the entire game: inline CSS, markup, and one IIFE-wrapped `<script>` block using the 2D canvas API. No build step, no dependencies, no bundler.
- `README.md` — minimal project readme.

To play, open `index.html` directly in a browser, or serve the directory with any static file server.

## Working conventions

- **Keep it a single file.** Do not introduce a build system, framework, or external assets unless the user asks for it. New code goes into the existing `<style>` and `<script>` blocks.
- **Keep the IIFE and `'use strict'`.** Game state lives in closure variables; avoid leaking globals.
- **Do not add external network dependencies.** The page currently loads nothing remote. Audio is synthesized with the Web Audio API and visuals are drawn on canvas.
- **Preserve the mobile layout.** The viewport meta disables zoom and the touch controls (joystick, FIRE, BOMB) are required on touch devices. Test layout changes at phone width.
- **Respect the reduced-motion setting.** Screen shake, flashes, and banner animations are gated by `body.reduced-motion` and the `skyfighter.reducedMotion` preference. New motion effects should honor it.

## Code map (`index.html`)

Approximate locations; line numbers drift as the file changes.

| Area | Where to look |
| --- | --- |
| Styles and HUD layout | `<style>` block, top of file |
| DOM references | Top of the script block (`getElementById` calls) |
| Persistent settings | `STORAGE_*` keys: best score, mute, difficulty, reduced motion |
| Difficulty tuning | `DIFFICULTIES` (spawn rate, enemy speed, shot chance, lives, bombs, boss HP multiplier) |
| Stage progression | `KILLS_PER_STAGE`, `THEMES` (sky palettes cycled per stage) |
| Enemy definitions | `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`; `minStage` gates appearance) |
| Bosses | `BOSSES` (name, colors, HP multiplier); boss attacks in `fireRadial`, `fireAimedSpread`, `fireSpiralBurst`, `fireDoubleRing`, etc. |
| Update loop | `update(dt)`; `dt` is clamped to 50 ms |
| Rendering | `draw()` and `drawPlane` / `drawBossShip` / `drawClouds` |
| Audio | `ensureAudio`, `beep`, `noiseBurst`; audio starts only after a user gesture |
| Input | Keyboard handlers, mouse/pointer canvas handling, touch joystick and buttons |
| Game lifecycle | `resetGame`, `loseLife`, `endGame`, `togglePause` |

## Controls (for reference when changing input)

- Mouse: move to steer, click to fire.
- Arrows / WASD: move. Space: fire. X or Shift: smart bomb. P or Esc: pause.
- Touch: drag left side to fly, FIRE and BOMB buttons on the right.

## Testing

There is no test suite or linter configured. Verify changes by:

1. Opening `index.html` in a browser and playing through at least one stage.
2. Checking all three difficulties if you touch balance values.
3. Checking the layout at a phone-sized viewport if you touch CSS or HUD elements.
4. Confirming the browser console shows no errors.

If you add tests or tooling, document the commands here.

## Git

- Develop on the branch assigned for the session. Do not push to other branches without explicit permission.
- Write commit messages that describe the gameplay or code change, not the file diff.
