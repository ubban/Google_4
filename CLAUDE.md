# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. The entire game is a single self-contained file, `index.html`, with inline CSS and one inline `<script>` (no build step, no bundler, no dependencies). `README.md` is a placeholder.

There is no `package.json`, no test suite, no linter, and no CI configuration. Verify changes by opening `index.html` in a browser (or serving the directory with any static server, e.g. `python3 -m http.server`).

## Repository layout

- `index.html` — the whole game:
  - `<style>` (approx. lines 10–359): dark color scheme, HUD, overlays, touch controls, responsive canvas sizing.
  - `<body>` markup (approx. lines 360–421): canvas `#gameCanvas`, HUD elements, start/pause overlays, touch controls, and mute/motion/pause buttons.
  - `<script>` (approx. lines 422–1667): wrapped in an IIFE. Holds the audio engine, config tables, entity logic, rendering, input handling, and the `requestAnimationFrame` loop.
- `README.md` — placeholder.

## Architecture notes (inside the script)

- **Fixed logical resolution:** `BASE_W = 480`, `BASE_H = 720`. `resize()` scales the canvas to fit the window (capped at 1.6×). Game coordinates always use the 480×720 space.
- **Config tables** near the top of the script:
  - `DIFFICULTIES` (easy / normal / hard): spawn rates, enemy speed, shoot chance, starting lives and bombs, boss HP multiplier.
  - `KILLS_PER_STAGE` (18) controls stage progression.
  - `THEMES` — six sky palettes, cycled per stage.
  - `ENEMY_TYPES` — `grunt`, `interceptor` (weaving), `tank` (4 HP, unlocks at stage 2).
  - `BOSSES` — six boss designs, cycled by `(stage - 1) % BOSSES.length`. Boss HP scales with stage and `hpMul`.
- **Weapons:** two types, `vulcan` and `laser`, toggled by the weapon power-up (`type === 'weapon'`). `fireWeapon()` implements both.
- **Audio:** all sound is synthesized with the Web Audio API (`beep`, `noiseBurst`, and the `sfx` map). The `AudioContext` is created lazily by `ensureAudio()`, which is called from user-gesture handlers. Keep it that way; browsers block audio created before a gesture.
- **Performance:** `trackPerf()` samples frame times and drops `quality` (full → medium → low) when the average frame time is high. New visual effects should respect `quality`.
- **Accessibility:** `reducedMotion` (defaults from `prefers-reduced-motion`, user-overridable) gates screen shake and flashes. `announce()` writes to the `#srLive` live region.
- **Persistence:** `localStorage` keys, all prefixed `skyfighter.`:
  - `skyfighter.bestScore`
  - `skyfighter.muted`
  - `skyfighter.difficulty`
  - `skyfighter.reducedMotion`
  Wrap any new storage access in try/catch, since storage can be unavailable (private windows, blocked site data).
- **Input:** keyboard (arrows/WASD move, Space fires, X or Shift bombs, P or Escape pauses), mouse on the canvas (the ship follows the cursor; hold the button to fire), and touch (virtual joystick in `#moveZone`, plus `#fireBtn` and `#bombBtn`). Touch detection uses `isTouchDevice`.
- **Game loop:** `loop(now)` clamps `dt` to 50 ms, then calls `update(dt)` and `draw()` only when `running && !paused`. `resetGame()` initializes all game state.

## Conventions

- Keep the game as a single HTML file unless the user asks for a restructure. Don't introduce a build step, framework, or external dependency without asking.
- Put new tunables in the existing config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding magic numbers in update/draw code.
- Stay consistent with the existing style: 2-space indentation, `const`/`let`, arrow functions for callbacks, and short helper functions with the `sfx.*` / `draw*` naming pattern.
- Game coordinates are in the 480×720 logical space. Do not use raw `window` or CSS pixel sizes for gameplay math.
- Respect `reducedMotion` and `quality` when adding effects.
- Preserve the touch and keyboard parity: any new control needs both input paths (or a clear reason it doesn't).

## Verifying changes

Since there are no automated tests:

1. Open `index.html` in a desktop browser and a mobile-sized viewport (or use device emulation) to check layout at phone width, with no horizontal scroll.
2. Play through at least one stage transition and one boss fight after gameplay changes.
3. Check the pause, mute, difficulty, and reduced-motion toggles still work and persist across reloads.
4. Check the browser console for errors.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-mv8l79`). Do not push to other branches without explicit permission.
- Commit with a clear message, then `git push -u origin <branch>`. Never force-push shared history.
- Do not open pull requests unless the user explicitly asks for one.
