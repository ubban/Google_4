# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only substantive content is **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single-file HTML5 canvas game.

## Repository layout

| Path        | Purpose                                                                 |
|-------------|-------------------------------------------------------------------------|
| `index.html` | The entire game: markup, CSS (`<style>`, ~lines 10–360), and JavaScript (`<script>`, ~lines 422–1669). |
| `README.md`  | Minimal project README (currently just the title).                     |

There is no build system, package manager, test suite, or linter. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Architecture of `index.html`

The script is one IIFE (`'use strict'`) with no modules or external dependencies. Key sections, in source order:

- **DOM references** – cached at the top of the IIFE (`canvas`, HUD elements, overlay, touch controls).
- **Persistence** – `localStorage` keys prefixed `skyfighter.`: `bestScore`, `muted`, `difficulty`, `reducedMotion`. Every read/write should tolerate missing or unavailable storage.
- **Accessibility** – `announce()` writes to the `#srLive` live region. Reduced-motion is honored from the OS preference and can be toggled in-game.
- **Adaptive quality** – `trackPerf()` samples frame times and steps a `quality` level (0–2) up or down to protect frame rate.
- **Tuning tables** – `DIFFICULTIES` (spawn rates, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six background palettes cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled by stage).
- **Audio** – Web Audio synthesis only (`beep`, `noiseBurst`, `sfx.*`); no audio files. `ensureAudio()` must run from a user gesture.
- **HUD helpers** – `renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`, `flashHit`, `flashBomb`.
- **Input** – keyboard (`keys[e.code]`), mouse (`canvasPointFromEvent`), and touch (virtual joystick in `moveZone`, `fireBtn`, `bombBtn`).
- **Game state** – `resetGame()` initializes all mutable state; `update(dt)` advances the simulation; `draw()` renders it.
- **Weapons and power-ups** – `fireWeapon()` (Vulcan and Laser, each with 3 levels), `applyPowerUp()` (`life`, `bomb`, `weapon`), `useBomb()` (clears screen, damages bosses).
- **Bosses** – `spawnBoss()`, `updateBoss()`, `killBoss()`, and the `BOSS_PATTERNS` array of bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring).
- **Game flow** – `loseLife()`, `endGame()`, `togglePause()`, and the `loop(now)` `requestAnimationFrame` driver. `dt` is clamped to 50 ms.

## Controls (for reference when editing input code)

- Keyboard: Arrows / WASD move, Space fires, X or Shift bombs, P or Esc pauses.
- Mouse: move to steer, click to fire.
- Touch: drag on the left zone to fly, FIRE and BOMB buttons on the right.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. The single-file layout is intentional.
- Use `const`/`let`, the existing 2-space indentation, and single quotes in JavaScript to match the file.
- Keep the game loop frame-rate independent by scaling movement and timers by `dt`.
- Do not introduce external CDN scripts, fonts, or frameworks without asking.
- When adding a tuning value, put it in the appropriate constant table (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, etc.) rather than hard-coding it in logic.
- Any new `localStorage` key should use the `skyfighter.` prefix and be wrapped in try/catch.

## Verifying changes

No automated tests exist. For changes to gameplay or rendering, open `index.html` in a browser and play through at least one stage and one boss on each difficulty you touched. For layout changes, check both desktop and a narrow (phone-width) viewport. Also confirm the browser console shows no errors.

## Git

- Development branch for this work: `claude/gifted-tesla-3hc2n8`.
- Commit messages should be short imperative summaries, with a body for non-trivial changes (see the existing commit `c4dc8f6` for style).
- Do not open pull requests unless explicitly asked.
