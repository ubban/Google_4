# CLAUDE.md

Guidance for working in this repository.

## Project overview

Google_4 is a small, dependency-free front-end project. Its one substantive piece is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in a browser on an HTML5 canvas.

- `index.html` — the entire game: markup, CSS (`<style>`, ~line 10) and JavaScript (`<script>`, ~line 422). Single file, no build step.
- `README.md` — minimal project readme.

There is no `package.json`, no bundler, no test suite and no linter configured.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`). Nothing needs to be installed.

## Architecture of the game script

The script is one IIFE (`'use strict'`) that grabs DOM elements by id at the top, then holds all state in module-level `let`s.

Key sections, in file order:

- **Storage keys** — `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` (localStorage).
- **Adaptive performance** — `trackPerf` lowers/raises a `quality` level (0–2) based on rolling frame time.
- **Config tables** — `DIFFICULTIES` (easy/normal/hard), `KILLS_PER_STAGE`, `THEMES` (sky palettes cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six stage bosses, each with its own attack patterns in `BOSS_PATTERNS`).
- **Audio** — Web Audio synth (`beep`, `noiseBurst`, `sfx`); `ensureAudio()` must run from a user gesture.
- **Input** — keyboard (`keys[e.code]`), mouse steering on the canvas, a touch joystick (`moveZone`) and FIRE/BOMB buttons.
- **Game loop** — `resetGame`, `update(dt)`, `draw()`, and `loop(now)`. Entities are plain objects in arrays (enemies, bullets, power-ups, explosions).
- **Weapons & power-ups** — `fireWeapon` (Vulcan/Laser, levels 1–3), `applyPowerUp` (`life`, `bomb`, `weapon`), `useBomb`.
- **Bosses** — `spawnBoss`, `updateBoss`, `killBoss`; the boss health bar is `bossBarWrap`.

Controls (also shown in `#controlsHint`):

- Keyboard: Arrows/WASD move, Space fire, X or Shift bomb, P or Esc pause.
- Mouse: move to steer, click to fire.
- Touch: drag left side to fly, FIRE and BOMB buttons.

## Conventions

- Keep the game in `index.html` unless there is a clear reason to split it. Do not add external scripts, fonts or CDN dependencies without a reason; the project is currently fully self-contained.
- Preserve the existing style: 2-space indentation, single quotes in JS, `const` by default, section comments in the `// ---------- Name ----------` form.
- Gameplay tuning lives in the config tables near the top of the script. Prefer adjusting those values over hard-coding numbers in update logic.
- Respect the accessibility features already present: the `srLive` live region (`announce()`), the reduced-motion toggle (screen shake, flashes and pulses are gated on `reducedMotion`), and the `prefers-reduced-motion` default.
- Any new persistent setting should use a `skyfighter.*` localStorage key and be read/written inside try/catch-safe code paths consistent with the existing ones.
- Keep layout working at phone width; the game uses `viewport-fit=cover` and touch controls, and `resize()` scales to `BASE_W × BASE_H` (480 × 720).

## Verifying changes

No automated tests exist. For gameplay or UI changes:

1. Open `index.html` in a browser (or a local static server) and check the browser console for errors.
2. Exercise the affected path: start a game, change difficulty, trigger the change (e.g. a boss fight for boss changes, a bomb for bomb changes), pause/resume, and game over.
3. For touch changes, test with device emulation at phone width.

Say explicitly in any summary what was and was not verified in a browser.

## Git

- Development branch for automated work: `claude/gifted-tesla-im18v9`. Do not push to other branches without explicit permission.
- Do not open pull requests unless asked.
