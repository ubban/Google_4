# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a
single-page HTML5 canvas game.

- `index.html` — the entire game: inline `<style>`, markup, and one inline `<script>`
  (an IIFE). There is no build step, no bundler, no package manager, and no external
  dependencies.
- `README.md` — minimal placeholder.

There is no test suite, linter, or CI configured in the repo.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server
(for example `python3 -m http.server` and visit `http://localhost:8000`). No install step.

## Code layout inside `index.html`

- **Persistence keys** (`localStorage`): `skyfighter.bestScore`, `skyfighter.muted`,
  `skyfighter.difficulty`, `skyfighter.reducedMotion`. Reads and writes should stay
  wrapped so the game still works when storage is unavailable (private mode, blocked).
- **Tuning tables** near the top of the script: `DIFFICULTIES` (spawn rates, enemy speed,
  shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES`,
  `ENEMY_TYPES`, `BOSSES`. Change balance here rather than inline in update logic.
- **Canvas sizing**: logical resolution is `BASE_W = 480` × `BASE_H = 720`, scaled by
  `resize()` to fit the viewport.
- **Game loop**: `update(dt)` advances simulation; drawing helpers (`drawPlane`,
  `drawBossShip`, etc.) render each frame. `resetGame()` restores state for a new run.
- **Weapons and bombs**: `fireWeapon()` (Vulcan/Laser, 3 power levels), `useBomb()`
  (limited smart bombs that clear the screen and damage bosses).
- **Bosses**: `spawnBoss()`, `updateBoss(dt)`, and the `BOSS_PATTERNS` array, which
  holds the multi-pattern attack functions (radial, aimed spread, columns, spiral,
  cross, homing, double ring).
- **Audio**: Web Audio API synthesis (`ensureAudio`, `beep`, `noiseBurst`). Audio is
  created lazily on first user gesture; keep it that way for browser autoplay policies.
- **Input**: keyboard (arrows/WASD-style `keys[e.code]`, `Space` fires, `KeyP`/`Escape`
  pause, `KeyX`/`Shift` bomb), mouse (canvas `mousemove`/`mousedown`), and touch
  (joystick on the move zone, fire and bomb buttons).

## Conventions

- Keep the game a **single self-contained HTML file** unless the user asks for a
  restructure. Do not add a build system or npm dependencies without being asked.
- Match the existing style: 2-space indentation, `const`/`let`, plain functions inside the
  IIFE, no frameworks.
- Preserve mobile behavior when changing input code: `touch-action: none`, passive-false
  listeners where `preventDefault` is needed, and safe-area insets in the HUD.
- Respect the reduced-motion setting when adding screen shake, flashes, or other motion
  effects.
- Keep the page's `<title>`, meta description, and theme color consistent with the game
  name and palette.

## Verifying changes

No automated tests exist. For gameplay or UI changes:

1. Open `index.html` in a browser (or run the static server above).
2. Exercise the affected path: start a run, check the HUD, fire and bomb, trigger a
   stage transition and a boss fight if the change touches them, and check pause/resume.
3. Check the layout at a phone-sized viewport if the change touches the HUD, overlays,
   or touch controls.
4. Confirm there are no console errors.

Say explicitly in the final report when a check was not run.

## Git

- Develop on the designated feature branch for the session (`claude/gifted-tesla-bh5hpk`).
  Do not push to other branches without explicit permission. Do not open a pull request
  unless asked.
- Commit messages should be short and imperative, with a body that explains the why for
  larger changes (the existing history follows this pattern).
