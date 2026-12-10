# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up.

- `index.html` — the entire game: markup, CSS, and one inline `<script>`. There is no build step, bundler, or package manager.
- `README.md` — minimal project readme.

Git history: `Initial commit` → `Add Sky Fighter: Raiden-style vertical shoot-em-up game`.

## Running and testing

- Open `index.html` directly in a browser, or serve the folder with any static server (e.g. `python3 -m http.server`).
- There is no test suite, linter, or CI configured. Verify changes by loading the page and playing it (keyboard and, if relevant, touch layout).
- For a quick syntax check of the inline script, extract the `<script>` block and run `node --check` on it.

## Code layout inside `index.html`

- **HTML** (~line 362 onward): `#container` holds the `#gameCanvas`, the HUD (`#hud` with hearts, bombs, weapon, multiplier, score), the boss bar (`#bossBarWrap`), combo/stage banners, the top bar (mute, reduced-motion, pause buttons), touch controls (`#touchControls`: joystick zone, BOMB and FIRE buttons), and the start/pause `#overlay`.
- **CSS** (top of file): inline `<style>`. HUD and touch controls are positioned absolutely over the canvas; the canvas scales to fit the viewport.
- **Constants**: `STORAGE_*` keys (localStorage: best score, mute, difficulty, reduced motion), `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, and `BASE_W = 480`, `BASE_H = 720` (logical play-field size).
- **Systems**: audio (`ensureAudio`, `beep`, `noiseBurst`; Web Audio, created on first user gesture), input (`keys` map, joystick, touch/mouse fire), `resize`, `resetGame`, spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), combat (`fireWeapon`, `useBomb`, `update`), boss attack patterns (`BOSS_PATTERNS`, `updateBoss`, `fire*` helpers), state flow (`loseLife`, `endGame`, `togglePause`), and rendering (`draw*`, `draw`, and the `loop(now)` main loop).

## Controls (keep these in sync with the code and any in-game help text)

- Move: arrow keys / WASD (via the `keys` map), mouse position (steer by moving the mouse), or the on-screen joystick on touch devices.
- Mouse: move to steer, click to fire (the on-screen help text in `#controlsHint` says so; keep it in sync).
- Fire: Space (hold to fire); FIRE button on touch.
- Bomb: X or Shift; BOMB button on touch.
- Pause: P or Escape.

## Conventions

- Keep it a single self-contained file unless the user asks for a split. Do not add npm dependencies or a build step without asking.
- Use the existing style: 2-space indentation, `const`/`let`, small named functions, and game tuning values as named constants near the top of the script.
- Keep the layout working at phone width (the page sets `viewport-fit=cover` and uses `env(safe-area-inset-*)`) and keep touch controls usable.
- Respect the reduced-motion setting (`STORAGE_REDUCED`) for any new screen shake, flashes, or pulses. Route new sound effects through the existing audio helpers and respect the mute setting.
- Persist player preferences only through the existing `STORAGE_*` keys, wrapping storage access in try/catch so the game still runs when storage is blocked.
- Keep user-visible text accessible: announce important state changes through `announce()` (the `#srLive` live region).

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-smdr8f`). Do not push to other branches without permission.
- Only commit or push when asked, and do not open a pull request unless explicitly requested.
