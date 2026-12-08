# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in a single HTML5 `<canvas>` page.

- `index.html` — the entire game: markup, CSS, and JavaScript in one file (~1,700 lines, one IIFE `<script>` block).
- `README.md` — a stub. Its only content is a stray timestamp line, not real documentation.

There is no build step, no package manager, no bundler, no test suite, and no dependencies. Nothing is fetched from a CDN.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by loading the page and playing through the affected behaviour.
- For mobile-layout changes, check both touch and desktop viewports. The page uses `touch-action: none` and a fixed 480×720 logical canvas (`BASE_W`, `BASE_H`) scaled to fit the window.

## Architecture of `index.html`

The game lives in one IIFE. Keep new code inside that scope unless there is a reason not to.

- **Config tables** near the top of the script: `DIFFICULTIES` (spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (sky palettes per stage), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), and `BOSSES` (six bosses with colour and HP multipliers). Tune gameplay by editing these tables rather than hard-coding numbers in logic.
- **Audio**: a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, the `sfx` object). There are no audio files. Audio is created lazily on the first user gesture, so keep that ordering when adding sounds.
- **Game state and loop**: `resetGame()` initialises state; `update(dt)` advances the simulation; `loop` is driven by `requestAnimationFrame`. Drawing helpers include `drawPlane` and `drawBossShip`.
- **Weapons and bombs**: `fireWeapon()` (Vulcan/Laser, 3 power levels each), `useBomb()` (limited screen-clearing bombs that also damage bosses), and `applyPowerUp(type)`.
- **Bosses**: `spawnBoss()`, `updateBoss(dt)`, and the `BOSS_PATTERNS` array of bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring).
- **Persistence**: `localStorage` only, under `skyfighter.*` keys (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every access is a direct call with no try/catch, so changes to storage code should consider private-mode or blocked-storage cases.
- **Input**: keyboard (`keys` map, `window` keydown/keyup), mouse on the canvas, and a touch joystick plus FIRE and BOMB buttons. Touch controls are shown only on touch devices.
- **Accessibility**: a reduced-motion setting (which also reads `prefers-reduced-motion`), and an `aria-live` region (`srLive`) that `announce()` writes to.

## Controls (for reference when testing)

- Mouse: move to steer, click to fire. Arrow keys or WASD move. Space fires.
- X or Shift: bomb. P or Esc: pause.
- Touch: drag on the left to fly, tap FIRE, tap BOMB.

## Conventions

- Keep the game a single self-contained file unless the user asks for a split. Do not add a build system or dependencies without a clear reason.
- Use the existing naming style: `camelCase` for functions and variables, `UPPER_SNAKE_CASE` for config constants, and `STORAGE_*` for `localStorage` keys.
- Keep to the existing indentation (2 spaces) and the `'use strict'` IIFE structure.
- Preserve the game-state flags (`running`, `paused`, `gameOver`) when changing flow. Pause handling is centralised in `togglePause()`.
- Add a new enemy, boss, or theme by extending the relevant config table, not by copying logic.

## Git

- Develop on the branch the session was started on. Do not push to other branches without explicit permission.
- Commit messages should be short and imperative, describing the behaviour change.
