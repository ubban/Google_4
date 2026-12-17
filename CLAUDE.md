# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas game.

Files:

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (inline `<script>`, wrapped in one IIFE with `'use strict'`). About 1,670 lines.
- `README.md` — a one-line title. Keep it short.
- `CLAUDE.md` — this file.

There is no build system, package manager, bundler, test suite, or linter. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`). No install step is needed.

## Architecture of `index.html`

- **Rendering:** a single `<canvas id="gameCanvas">` drawn with the 2D context. The logical play field is `BASE_W = 480` by `BASE_H = 720`; `resize()` scales it to fit the viewport.
- **Main loop:** `loop(now)` calls `update(dt)` then `draw()` each frame via `requestAnimationFrame`. Keep per-frame work allocation-light.
- **Config tables** near the top of the script (edit these to tune balance, not the logic):
  - `DIFFICULTIES` — spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier for `easy`, `normal`, `hard`.
  - `KILLS_PER_STAGE` — kills needed to advance a stage.
  - `THEMES`, `ENEMY_TYPES`, `BOSSES` — stage visuals, enemy stats, boss definitions.
  - `BOSS_PATTERNS` — boss bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring).
- **Game flow:** `resetGame()` starts a run, `endGame()` finishes it, `togglePause()` pauses it, `killBoss()` and `loseLife()` handle progression and damage.
- **Audio:** synthesized with the Web Audio API (`beep`, `noiseBurst`, `ensureAudio`). No audio files.
- **Persistence:** `localStorage` under keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every access must stay wrapped so the game still works when storage is unavailable or blocked.
- **Accessibility and UI:** an ARIA live region (`srLive`) is announced through `announce()`. Respect the reduced-motion setting when adding screen shake, flashes, or other motion.

## Controls (for reference when editing input code)

- Move: arrow keys or WASD; touch joystick on touch devices.
- Fire: hold Space; touch fire button.
- Bomb: `X` or Shift; touch bomb button.
- Pause: `P` or Escape.
- Weapons switch through power-ups; there are Vulcan and Laser weapons with three levels each.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. This is a deliberate single-file design.
- Stay with vanilla JS and the existing style: `const`/`let`, arrow functions for handlers, two-space indentation, single quotes in JS.
- Do not add external libraries, CDN scripts, or web fonts without being asked.
- Keep the layout working on phones: the page uses `touch-action: none`, safe-area insets, and a fixed full-viewport container. Test changes to layout or HUD at narrow widths.
- Preserve the existing `localStorage` keys so saved best scores and settings survive updates.

## Verification

There are no automated tests. After changing game logic, load `index.html` in a browser (or use a headless browser) and check at minimum: the title overlay appears, a run starts, firing and bombs work, pausing works, and a game over updates the best score. Say clearly in your summary if you could not run it.

## Git

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-4ngcr0`). Do not push to other branches without permission.
- Commit only when asked. Do not open pull requests unless explicitly requested.
