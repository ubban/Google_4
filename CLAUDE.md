# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game lives in a single file, `index.html`, which contains inline CSS, a canvas-based game loop, and inline JavaScript wrapped in one IIFE. `README.md` contains only the title.

There is no build step, package manager, test suite, linter, or CI configuration in the repo.

## Repository layout

- `index.html` — the whole game (markup, styles, and script).
- `README.md` — project title only.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Architecture of `index.html`

- **Markup**: a `#container` holds the `<canvas id="gameCanvas">`, a `#hud` (score, best, multiplier, weapon, hearts, bombs), a boss bar, a combo popup, a stage banner, a top bar (mute, reduced-motion, pause), touch controls (`#moveZone` joystick, `#fireBtn`, `#bombBtn`), and an `#overlay` title/difficulty/stats card.
- **Constants** (near the top of the script): `DIFFICULTIES`, `KILLS_PER_STAGE` (18), `THEMES` (six per-stage sky palettes), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), and `BOSSES` (six boss definitions). Tune game balance here first.
- **Canvas**: fixed logical size `BASE_W × BASE_H` (480 × 720), scaled by `resize()` to fit the viewport.
- **Game loop**: `update(dt)` then `draw()`, driven by `loop(now)`. Movement, firing, collisions, power-ups, and boss attacks (`BOSS_PATTERNS`, `updateBoss`) are all in `update`/helpers.
- **Audio**: Web Audio API synthesized sound effects (`beep`, `noiseBurst`, `sfx` object). Audio is initialized lazily via `ensureAudio()` on first user gesture.
- **Persistence**: `localStorage` keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, and `skyfighter.reducedMotion`. All reads currently assume storage is available; keep new storage access defensive if added.
- **Accessibility**: a `#srLive` polite live region for announcements (`announce()`), and a reduced-motion mode that disables screen shake, flashes, and pulses. It defaults from `prefers-reduced-motion` unless the user has set a preference.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | Arrow keys or WASD | Left-side joystick |
| Fire (hold) | Space | FIRE button |
| Mouse | Move cursor over the canvas to steer; hold the mouse button to fire | — |
| Smart bomb | X or Shift | BOMB button |
| Pause | P or Escape | ⏸ button |

## Gameplay reference

- **Difficulties** (`easy` / `normal` / `hard`) set spawn rate, enemy speed, enemy shot chance, starting lives and bombs, and boss HP multiplier.
- **Stages** advance after `KILLS_PER_STAGE` kills (18), with a stage banner and a themed sky per stage (`THEMES`). Stage waves build up to a boss fight (`spawnBoss`, `BOSSES`).
- **Weapons**: Vulcan and Laser, each with power levels, upgraded through weapon power-ups.
- **Power-up types**: `life`, `bomb`, `weapon`.
- **Score**: a kill-chain multiplier (`addScore`, `breakChain`) rewards consecutive kills.

## Conventions for changes

- Keep the game as a single self-contained HTML file unless the user asks for a restructure. Do not add a bundler, framework, or npm dependencies without explicit approval.
- Keep all game-balance numbers in the constants tables rather than scattering magic numbers through the loop.
- Preserve the logical 480 × 720 coordinate space; do not hard-code screen pixel sizes.
- Any new input must work on both keyboard and touch, and any new visual effect must respect `reducedMotion`.
- Any new user-visible state change should call `announce()` where it helps screen-reader users.
- Use `localStorage` only through guarded access and only for per-player preferences.

## Verification

There are no automated tests. To verify a change:

1. Open `index.html` in a browser (or serve it locally) and check the browser console for errors.
2. Play through at least one full stage and a boss fight on the affected difficulty.
3. Check keyboard and touch controls if input code changed, and toggle reduced motion if visuals changed.
4. Confirm the best score, mute, and difficulty persist across a page reload.

If you add a test harness or tooling, document its commands in this file.

## Git

- Develop on the branch assigned to the session; do not push to other branches without permission.
- Commit messages should describe the gameplay or code change in the imperative mood.
