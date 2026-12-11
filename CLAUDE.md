# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a single-page HTML5 canvas game called **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game (markup, CSS, and JavaScript) lives in one file: `index.html`. There is no build step, no package manager, no bundler, no test suite, and no external assets. Audio is synthesized with WebAudio.

`README.md` is a stub and does not describe the project; treat `index.html` as the source of truth.

## Repository layout

```
index.html   # The whole game: <style> (~lines 1-420), HTML overlay/HUD markup, and one <script> (~line 422 to end)
README.md    # Minimal stub
```

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by loading the page and playing through the affected path. Check the browser console for errors.
- For mobile-layout changes, check at phone width (the page uses `viewport-fit=cover` and safe-area insets) and confirm there is no horizontal scroll.

## Code structure inside the `<script>`

The script is a single IIFE with `'use strict'`. Sections are marked with `// ---------- Name ----------` comments; keep that convention when adding code.

Key sections, in file order:

- **DOM references**: `const ... = document.getElementById(...)` at the top of the IIFE.
- **Storage keys**: `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`. All use the `skyfighter.*` prefix. Reads and writes go through `localStorage` directly.
- **Adaptive performance** (`quality`, `trackPerf`): tracks frame times and steps render quality 0 → 2 when frames run slow.
- **Config tables**: `DIFFICULTIES` (spawn rates, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (sky palettes per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six boss definitions, cycled by stage).
- **Audio** (`sfx`, `ensureAudio`): WebAudio synth. Audio context is created lazily on the first user gesture via `ensureAudio()`. Keep it that way; browsers block audio before a gesture.
- **Canvas sizing** (`BASE_W = 480`, `BASE_H = 720`, `resize`): the game uses a fixed logical resolution scaled to fit the window.
- **Input**: keyboard (`keydown`/`keyup` on `window`), mouse steering on the canvas, a touch joystick and FIRE/BOMB buttons, plus the `keys` map.
- **Game state**: `resetGame()` initializes `score`, `lives`, `running`, `paused`, `gameOver` and related variables.
- **Drawing**: `drawPlane`, `drawBossShip`, `drawClouds`, and the main `draw()`.
- **Update logic**: `update(dt)` for the player, enemies, bullets, power-ups, and collisions. `updateBoss(dt)` handles boss movement and the `BOSS_PATTERNS` attack list.
- **Main loop**: `loop(now)` clamps `dt` to 0.05s, calls `trackPerf`, then `update` and `draw` only when `running && !paused`. Keep `dt`-based movement so the game behaves the same across frame rates.

## Conventions

- Keep everything in `index.html` unless the user asks to split it. Do not introduce a build tool, framework, or npm dependencies without asking.
- Use `const`/`let`, match the existing 2-space indentation, and keep the single-quote string style used in the script.
- Gameplay numbers belong in the config tables near the top of the script (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, etc.), not hard-coded in update logic, so they can be tuned in one place.
- Movement and timers should use the `dt` passed to `update`, never frame counts.
- Any new persisted setting should get a `skyfighter.*` storage key and be read with a fallback for a missing or invalid value, as the existing settings do.
- Respect the reduced-motion setting (`reducedMotion`) for new screen-shake, flash, or animation effects.
- Keep new UI accessible: announce important state changes through the existing `announce()` helper, which feeds the `srLive` live region.
- Touch and keyboard controls must both keep working. Input from the keyboard/joystick takes priority over mouse steering.

## Controls (for reference when testing)

- Move: mouse (hover to steer), Arrow keys or WASD, touch joystick.
- Fire: hold Space, hold left mouse button, or hold the FIRE button.
- Bomb: X or Shift, or the BOMB button.
- Pause: P or Escape, or the pause button.

## Git

- Development branch for this repo: `claude/gifted-tesla-4yvucj`. Push there, not to other branches, unless the user says otherwise.
- Do not create pull requests unless the user asks for one.
