# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo holds **Sky Fighter**, a single-page HTML5 canvas vertical shoot-'em-up in the style of Raiden. The whole game is one file: `index.html` (~1,670 lines, inline `<style>` and one inline `<script>`). `README.md` is a placeholder.

There is no build system, package manager, bundler, test suite, or linter. Nothing needs to be installed. To run the game, open `index.html` in a browser.

## Repository layout

- `index.html`: the entire game.
  - Lines ~10–361: inline CSS (dark color scheme, HUD pills, overlay card, touch controls, reduced-motion styles).
  - Lines ~362–421: DOM markup (canvas, HUD, boss bar, top-bar buttons, touch controls, start overlay).
  - Lines ~422 onward: a single IIFE with `'use strict'` that holds all game logic, rendering, audio, and input.
- `README.md`: placeholder content.
- `CLAUDE.md`: this file.

## Architecture of the game script

Everything lives inside one IIFE. Key sections, roughly in file order:

- **DOM refs and storage keys**: `STORAGE_*` constants use the `skyfighter.*` prefix (`bestScore`, `muted`, `difficulty`, `reducedMotion`).
- **Adaptive performance**: `trackPerf` samples frame times and steps `quality` between 0 (full), 1 (medium), and 2 (low).
- **Tuning tables**:
  - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rate, enemy speed, shoot chance, starting lives and bombs, and a boss HP multiplier.
  - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
  - `THEMES` (6 sky palettes, cycled by stage).
  - `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`, with `minStage` gates).
  - `BOSSES` (6 bosses, each with colors and an `hpMul`).
- **Audio**: `ensureAudio`, `beep`, and `noiseBurst` use the Web Audio API and are created on first user gesture.
- **Game state and loop**: `resetGame`, `update(dt)`, `draw()`, and `loop(now)`. Update and draw are separate functions called from a `requestAnimationFrame`-style loop.
- **Weapons and bombs**: `fireWeapon` (Vulcan/Laser with 3 power levels), `useBomb` (clears the screen and damages bosses).
- **Bosses**: `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring), driven by `updateBoss` and finished by `killBoss`.
- **Power-ups**: `maybeSpawnPowerUp` drops `life`, `bomb`, or `weapon` pickups. `applyPowerUp` applies them.
- **Input**:
  - Keyboard: `keys[e.code]` for movement, Space fires, `KeyX`/Shift bombs, `KeyP`/Escape pauses.
  - Mouse: canvas `mousemove`/`mousedown`, plus a FIRE button.
  - Touch: a floating joystick in the left zone, plus FIRE and BOMB buttons.
- **Persistence**: `localStorage` only, via the `skyfighter.*` keys above. Every access is currently unguarded.
- **Accessibility**: a `#srLive` aria-live region fed by `announce()`. A reduced-motion toggle disables screen shake, flash, and pulse. The initial value follows `prefers-reduced-motion`.

## Conventions

- Keep the game as a single self-contained HTML file with no external dependencies unless the user asks otherwise. The file has no CDN links today.
- Keep all game code inside the existing IIFE. Don't add globals.
- Tune gameplay through the existing tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`, `THEMES`) rather than adding magic numbers in the update loop.
- Use the existing `skyfighter.*` localStorage key prefix for any new persisted setting.
- Match the existing style: 2-space indent, single quotes in JS, `const` by default, and arrow functions for callbacks.
- Preserve mobile and touch behavior. Layout uses `touch-action: none`, `viewport-fit=cover`, and `env(safe-area-inset-*)`. Keep these working when changing the HUD or controls.
- Preserve the reduced-motion path when adding visual effects that shake, flash, or pulse the screen.

## Verifying changes

No automated checks exist. For any change to `index.html`:

1. Open the file in a browser (desktop and, if the change touches input or layout, a narrow mobile viewport).
2. Start a game, then check the affected path: firing, bombs, a stage transition, a boss fight, pausing, and game over.
3. Confirm no errors in the browser console.
4. Check that the best score and difficulty persist across a reload.

Playwright is available in the cloud environment if you need to automate this. Chromium lives at `/opt/pw-browsers/chromium` and is already configured for `require('playwright')`.

## Git

- Development branch: `claude/gifted-tesla-hzr02p`. Push there with `git push -u origin <branch>`.
- Commit messages in this repo are short imperative summaries with an optional body of bullet points (see `c4dc8f6`).
- Don't open pull requests unless the user asks for one.
