# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project containing **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser on a single HTML canvas.

- `index.html` — the entire game: markup, CSS (`<style>`), and JavaScript (`<script>`) in one file (~1,670 lines).
- `README.md` — minimal project readme.

There is no build system, package manager, bundler, framework, or test suite. Do not introduce one unless asked.

## Running and testing

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by loading the game and playing through the affected behavior (start, shooting, bombs, power-ups, boss fights, pause, game over).
- Check both desktop (keyboard/mouse) and touch layouts when changing HUD, overlays, or controls.

## Code structure (`index.html`)

- **Markup**: `#container` wraps `#gameCanvas`, a `#hud` (score, best, multiplier, weapon, hearts, bombs), overlays (start / pause / game over with difficulty buttons), a `#touchControls` layer (joystick, FIRE, BOMB), and accessibility elements (`#srLive` live region, `#vignette`, `#flash`).
- **Script**: everything lives in one IIFE with `'use strict'`. Do not leak globals.
  - Config: `DIFFICULTIES` table (per-difficulty tuning used by enemy/boss logic).
  - State: `player`, enemy/bullet/power-up arrays, boss state, `keys`, `firing`.
  - Core loop: `update(dt)` for simulation, `draw()` for rendering, `loop(now)` driving both via `requestAnimationFrame`.
  - Audio: a small WebAudio `sfx` helper (`beep`, `noiseBurst`, etc.). Audio is created lazily via `ensureAudio()` on user gesture.
  - Weapons: `fireWeapon()` with `vulcan` and `laser` types; power-ups are `life`, `bomb`, and `weapon` (see `applyPowerUp`).
  - Bosses: `spawnBoss`, `updateBoss`, and a family of `fire*` pattern helpers (radial, aimed spread, columns, spiral, cross, homing, double ring), `killBoss`.
  - Persistence: `localStorage` keys prefixed `skyfighter.` (best score, mute, difficulty, reduced motion). Reads and writes should tolerate storage being unavailable.

## Conventions

- Keep the game in a single self-contained `index.html` unless the user asks for a split. No external network dependencies; the favicon is an inline data URI.
- Use the existing style: 2-space indentation, `const`/`let`, arrow functions for callbacks, and `addEventListener` wiring grouped by section.
- Time-based logic uses the `dt` passed to `update`. Don't tie gameplay to frame count.
- Respect the reduced-motion setting (`skyfighter.reducedMotion`) when adding screen effects like shake or flashes.
- Keep touch and mouse/keyboard input paths both working. Use `{ passive: false }` with `preventDefault` where the touch handlers need it.
- Keep HUD text accessible: announce important state changes through `#srLive`.

## Controls (for reference when testing)

- Move: Arrow keys / WASD, or mouse position on the canvas, or the touch joystick.
- Fire: Space or hold the mouse button, or FIRE button.
- Bomb: X or Shift, or BOMB button.
- Pause: P or Escape.
- Mute and motion toggles are in the HUD/overlay buttons.

## Git workflow

- Default development branch for this session: `claude/gifted-tesla-47uhia`. Commit and push there with `git push -u origin <branch>`.
- Do not push to `main` without explicit permission.
- Do not create pull requests unless explicitly asked.
- Keep commits focused; describe the gameplay or UI change in the message.
