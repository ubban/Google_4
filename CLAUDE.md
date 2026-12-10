# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Sky Fighter is a Raiden-style vertical shoot-'em-up that runs in the browser. The whole game is a single self-contained file, `index.html`: markup, CSS, and one inline `<script>` IIFE that drives a `<canvas>` game loop. There is no framework, no bundler, no `package.json`, and no external dependencies or CDN links. `README.md` is a placeholder and contains no project documentation.

## Repository layout

- `index.html` (~1670 lines): the entire game.
  - Lines ~10–362: inline `<style>` (HUD, overlays, touch controls, vignette, animations).
  - Line ~363: `<canvas id="gameCanvas">`, plus HUD and overlay DOM (start/pause/game-over screens, touch joystick and fire/bomb buttons).
  - Line ~422 onward: the game script, wrapped in an IIFE.
- `README.md`: placeholder.

## Running and testing

- No build step. Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There is no test suite, linter, or CI configuration in the repo. Verify changes by playing the game in a browser, ideally on both desktop and a phone-width viewport, since touch controls are part of the UI.

## Game architecture (inside `index.html`'s script)

- **Tunables** are `const` objects near the top of the script:
  - `DIFFICULTIES` (easy / normal / hard): spawn rate, enemy speed, enemy shoot chance, starting lives and bombs, boss HP multiplier.
  - `KILLS_PER_STAGE` (18), `ENEMY_TYPES` (grunt, interceptor, tank; each with `minStage`), `BOSSES` (six named bosses, cycled by stage, each with an `hpMul`), `THEMES` (per-stage backgrounds).
- **Main loop**: `loop(now)` is driven by `requestAnimationFrame`, clamps `dt` to 50 ms, then calls `update(dt)` and `draw()` while the game is running and not paused.
- **Update/draw split**: `update(dt)` advances all state (player, bullets, enemies, power-ups, explosions, boss); `draw()` renders only. Keep new logic on the correct side of that split.
- **Weapons**: `fireWeapon()` implements two weapons, `vulcan` (spread shot) and `laser` (pierce), each scaling with `player.level` (power-up level).
- **Bosses**: `BOSS_PATTERNS` holds bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring); `updateBoss` and `killBoss` manage phases and defeat.
- **Bombs** (`useBomb`) clear the screen; triggered by `X` / Shift or the on-screen bomb button.
- **Persistence**: `localStorage` keys are all prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every access must stay wrapped so the game still works if storage is unavailable.
- **Audio**: Web Audio API, created lazily in `ensureAudio()` after a user gesture. Sound effects are built from `beep()` and `noiseBurst()`; mute state is persisted.
- **Accessibility**: `announce()` feeds an ARIA live region; `reducedMotion` (defaults to the `prefers-reduced-motion` media query) disables screen shake and similar effects.

## Controls

- Keyboard: arrow keys / WASD to move (via `keys[e.code]`), Space to fire, `X` or Shift for a bomb, `P` or Escape to pause.
- Mouse: canvas follows the pointer; mouse down fires.
- Touch: left-side joystick zone to move, fire and bomb buttons on the right.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split it. If it is split, update this file's layout section.
- Use plain JavaScript and the existing style (2-space indent, `const`/`let`, arrow functions in callbacks, named helper functions inside the IIFE).
- Don't add external scripts, fonts, or CDN links without discussing it first; the game is intentionally self-contained.
- Canvas coordinates are based on `BASE_W` × `BASE_H` (480 × 720), scaled by `resize()`. Gameplay values should be expressed in that space.
- Preserve touch behaviour: `touch-action: none` and `preventDefault` on game controls are intentional.

## Git

- Development branch for this session: `claude/gifted-tesla-4e5noq`. Push there; do not push to other branches without permission.
- Keep commit messages short and in the imperative mood.
