# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a single-file, Raiden-style vertical shoot-'em-up that runs in the browser. There is no build step, no package manager, and no test suite.

Files:

- `index.html` — the entire game: inline `<style>`, HTML overlay/HUD markup, and one inline `<script>` IIFE that drives a `<canvas>` (2D context).
- `README.md` — placeholder; currently just the project title.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`). Nothing needs to be installed.

## Architecture (inside `index.html`)

Everything lives in one IIFE (`(function () { 'use strict'; ... })();`). Nothing is exported and no globals are added, so keep new code inside that scope.

Major sections, in file order:

- **Config tables** — `DIFFICULTIES` (spawn rates, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky/cloud/sun palettes), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (six boss designs cycled per stage), `BOSS_PATTERNS` (bullet patterns).
- **Persistence** — `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). All reads/writes are best-effort; the game must still run if storage is unavailable.
- **Audio** — a lazily created `AudioContext` (`ensureAudio()`), with `beep()` / `noiseBurst()` helpers and an `sfx` object. Audio is started only from user gestures.
- **Input** — keyboard (`keys[e.code]`), mouse on the canvas, and touch joystick/fire/bomb buttons. Pause is `P`/`Esc`; bomb is `X` or Shift.
- **Game state & loop** — `resetGame()` initialises state; `update(dt)` advances simulation; `draw()` renders; `loop(now)` runs on `requestAnimationFrame` with `dt` clamped to 0.05 s.
- **Power-ups** — `applyPowerUp(type)` handles `life`, `bomb`, and `weapon` (weapon level 1→3, then toggles `vulcan`/`laser`).
- **Bosses** — `spawnBoss()`, `updateBoss()`, `killBoss()`, with patterns in `BOSS_PATTERNS`.
- **Accessibility** — `announce()` writes to a live region (`srLive`); a reduced-motion toggle (`motionBtn`) and a mute toggle (`muteBtn`) exist. Respect `prefers-reduced-motion` when adding visual effects such as shake or flashes.

### Conventions

- Keep the game as a single self-contained `index.html` unless the user asks for a split. Do not add a bundler, framework, or npm dependency without asking.
- Use plain ES2015+ JavaScript (`const`/`let`, arrow functions) — no transpilation.
- Use `dt`-scaled movement (seconds), not per-frame increments, so behaviour is frame-rate independent.
- Keep the HUD/DOM in sync via the existing `*El` references captured at the top of the IIFE; do not query the DOM repeatedly inside the loop.
- Tuning values live in the config tables above. Prefer adjusting those over hard-coding magic numbers in logic.
- Mobile matters: the canvas is sized by `resize()` against `BASE_W = 480` × `BASE_H = 720` and must stay playable at phone widths with no page scroll (`overflow: hidden` is set on `html, body`).

## Git workflow

- Develop on the branch assigned to the session (currently `claude/gifted-tesla-ajapp8`). Do not push to other branches without explicit permission.
- Do not create a pull request unless the user explicitly asks for one.
- Commit messages should be short, imperative, and describe the change (see `git log` for the existing style).

## Verification

There are no automated tests or linters configured. To verify a change:

1. Open `index.html` in a browser (or a headless Chromium via Playwright) and confirm there are no console errors.
2. Start a run, and check movement, firing, bombs, pause, game over, and the boss warning that fires after `KILLS_PER_STAGE` kills.
3. For layout changes, check at a phone-sized viewport as well as desktop.

Note that there are no tests to run, so say so explicitly when reporting results rather than implying coverage.
