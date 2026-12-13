# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** — a Raiden-style vertical shoot-'em-up written as a single-file HTML5 canvas game. Players fly a plane up the screen, switch between weapons, drop limited smart bombs, collect power-ups, and fight a boss at the end of each stage.

## Repository layout

- `index.html` — the entire game: markup, CSS (`<style>`), and JavaScript (`<script>`, one IIFE with `'use strict'`).
- `README.md` — minimal stub; keep it short.

There is no build step, package manager, bundler, or test suite. Do not add one unless asked.

## Running and checking changes

- Open `index.html` directly in a browser, or serve the directory with any static server.
- There are no automated tests or linters. Verify changes by playing the game in a browser: start a run, check the affected behavior, and check mobile layout (touch controls appear on touch devices).
- Syntax-check the inline script if you want a quick sanity check, e.g. extract the `<script>` block and run `node --check` on it.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | Arrow keys or WASD | Joystick (left zone) |
| Fire | Hold Space | Fire button (`#fireBtn`) |
| Smart bomb | X or Shift | Bomb button (`#bombBtn`) |
| Pause | P or Escape | HUD pause button (`#pauseBtn`, all platforms) |
| Mute | — | HUD mute button (`#muteBtn`, all platforms) |

## Code structure (inside the `<script>` IIFE)

- **Config tables** near the top: `DIFFICULTIES` (easy/normal/hard: spawn rate, enemy speed, enemy fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (kills needed before a boss warning), the stage background palettes, and the boss design list. Tune balance here rather than in the logic.
- **Persistence** uses `localStorage` with keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Always wrap access so the game still runs if storage is unavailable or throws.
- **Audio** is synthesized with the Web Audio API (`beep`, `noiseBurst`); audio is created lazily on the first user gesture (`ensureAudio`).
- **Game loop**: `loop(now)` → `update(dt)` → `draw()`. `update` handles input, spawning, collisions, weapons, power-ups, and the boss; `draw` renders everything to the canvas.
- **Weapons and bosses**: `fireWeapon`, `applyPowerUp`, and the `fire*` pattern helpers (radial, aimed spread, columns, spiral, cross, homing, double ring) drive boss attacks. `updateBoss`, `killBoss`, and `spawnBoss` manage boss phases.
- **UI**: the HUD is plain DOM (`#hud`, hearts, bombs, score, multiplier, weapon) updated from JS. Overlays, stage banners, combo pops, and the boss health bar are also DOM elements. Screen-reader announcements go through `announce()` into the `srLive` region.
- **Reduced motion**: respect the `reducedMotion` setting when adding screen shake, flashes, or other motion effects.

## Conventions

- Keep the project as a single self-contained HTML file unless the user asks for a split. No external network dependencies: inline all CSS and JS, and use data URIs for assets like the favicon.
- Match the existing style: 2-space indentation, `const`/`let`, arrow functions for callbacks, and short helper functions.
- Keep the game playable on phone-sized viewports (`touch-action: none`, safe-area insets, scaled canvas). Do not introduce layouts that scroll the page.
- Use `dt`-based movement so the game runs at the same speed across refresh rates.

## Git

- Develop on the branch assigned for the session. Do not push to `main` directly.
- Write commit messages in the imperative mood with a short summary line and a body explaining the gameplay or code change.
