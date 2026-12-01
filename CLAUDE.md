# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a single-file, browser-based Raiden-style vertical shoot-'em-up. The entire game (HTML, CSS, and JavaScript) lives in `index.html`. There is no build step, no package manager, and no test suite.

Files:

- `index.html` — the whole game. Inline `<style>` in the head, and one inline `<script>` block (around lines 422–1667) that runs the game loop, rendering, input, audio, and HUD.
- `README.md` — minimal project title only.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`). No install step is needed.

## Architecture (inside `index.html`)

The script is an IIFE-style block of plain JavaScript using a `<canvas id="gameCanvas">`. Key pieces:

- **Config tables** (near the top of the script): `DIFFICULTIES` (easy/normal/hard: spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes, cloud/sun colors), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six stage bosses), and `BOSS_PATTERNS`.
- **Persistence**: `localStorage` keys prefixed `skyfighter.` — `bestScore`, `muted`, `difficulty`, `reducedMotion`. Reads and writes are direct; keep any new keys under the same prefix.
- **Main loop**: `loop()` driven by `requestAnimationFrame`, calling `update()` and `draw()`.
- **Weapons**: `fireWeapon()` dispatches to pattern helpers (`fireRadial`, `fireSpiralBurst`, `fireHomingSeeded`, `fireCross`, `fireColumns`, `fireAimedSpread`, `fireDoubleRing`, etc.).
- **Bosses**: `spawnBoss`, `updateBoss`, `drawBossShip`, `killBoss`.
- **Audio**: Web Audio API via `ensureAudio()`, with `beep` and `noiseBurst` helpers. The `AudioContext` is created lazily on first user gesture; do not create it at load time.
- **Input**: mouse (move to steer, click to fire), keyboard (`keys[e.code]`; arrows/WASD move, Space fires, X/Shift bomb, P/Esc pause), and touch (virtual joystick via `joystickStart/Move/End`, plus fire and bomb buttons). The touch UI is shown only when `isTouchDevice` is true.
- **Motion**: `reducedMotion` toggles screen shake and similar effects; respect it when adding new visual effects.

## Conventions

- Keep the game as a single self-contained `index.html` unless the user asks for a split. Do not introduce a build tool, bundler, or npm dependencies without an explicit request.
- Use plain ES2015+ JavaScript and the existing style: 2-space indent, `const`/`let`, single quotes in JS.
- Add tunable numbers to the config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, etc.) rather than hard-coding them in logic.
- Mobile matters: the layout uses `viewport-fit=cover`, safe-area insets, and `touch-action: none`. Verify changes to HUD or controls don't break small screens.
- Don't add external network calls, analytics, or third-party assets.

## Verification

There are no automated tests or linters configured. To verify a change:

1. Open `index.html` in a browser (or serve it locally) and play through at least one stage and one boss.
2. Check the browser console for errors.
3. For UI or layout changes, check both a desktop viewport and a narrow phone-sized viewport.

If you add a test or lint setup, document the command here.

## Git

- Default development branch for this session: `claude/gifted-tesla-eyoq05`.
- Commit messages should be short, imperative, and describe the change (the existing history uses messages like "Add Sky Fighter: ...").
