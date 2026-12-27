# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up rendered on a single HTML5 `<canvas>`.

Files:

- `index.html` (~1,670 lines) — the entire game: markup, CSS (`<style>`, starts ~line 10), and JavaScript (`<script>`, starts ~line 422). Everything lives in one IIFE.
- `README.md` — minimal placeholder.
- No `package.json`, build step, bundler, linter, or test suite. There is nothing to install.

## How to run

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`). No build is needed.

## Verifying changes

There are no automated tests. For changes to gameplay or UI:

- Load the page in a browser and play through the affected path (start, fire, bomb, power-up pickup, boss fight, game over, pause, mute, difficulty change).
- Check the touch layout too when touching the controls or HUD (the touch UI is shown only on touch-capable devices).
- Playwright with the pre-installed Chromium is a good way to drive the page headlessly if a scripted check is needed.

## Code structure (inside `index.html`)

The script is one `'use strict'` IIFE. Major sections, in source order:

1. **DOM references and constants** — element lookups by ID, `STORAGE_*` localStorage keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (six boss definitions).
2. **Persistence and settings** — best score, mute, difficulty, and reduced-motion preference, all stored in `localStorage` under the `skyfighter.*` keys.
3. **Adaptive performance** — `trackPerf` samples frame time and steps a `quality` level (0 full, 1 medium, 2 low) to keep the frame rate up.
4. **Audio** — a lazily created `AudioContext` (`ensureAudio`), with `beep` and `noiseBurst` primitives and an `sfx` object of named sounds. Audio starts only after a user gesture.
5. **HUD and effects** — hearts and bombs rendering, combo pop-ups, stage banner, screen shake, hit and bomb flashes, `announce` for screen readers (`#srLive`).
6. **Input** — keyboard (`keys` map), mouse steering and click-to-fire on the canvas, and touch joystick plus FIRE/BOMB buttons.
7. **Game state and loop** — `resetGame`, `update(dt)` (movement, firing, collisions, spawning, stage progression), `draw()`, and `loop(now)` driven by `requestAnimationFrame`.
8. **Weapons and power-ups** — `fireWeapon` with the Vulcan and Laser systems (3 levels each); `applyPowerUp` handles `life`, `bomb`, and `weapon` pickups; `useBomb` clears the screen and damages bosses.
9. **Enemies and bosses** — `spawnEnemy`, `spawnBoss`, `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring), `updateBoss`, `killBoss`.
10. **Lives, game over, pause** — `loseLife`, `endGame` (writes the best score), `togglePause`.

Game rules worth knowing when editing:

- Difficulty (`easy` / `normal` / `hard`) sets spawn rates, enemy speed, enemy fire chance, starting lives and bombs, and a boss HP multiplier.
- A stage ends after `KILLS_PER_STAGE` kills (18) and then a boss fight begins. Stage `n` uses `THEMES[(n-1) % THEMES.length]` and the boss `BOSSES[(n-1) % BOSSES.length]`.
- Enemy types are gated by `minStage`: `grunt` and `interceptor` from stage 1, `tank` from stage 2.
- Kill-chain multiplier: `addScore` increments the chain and sets `multiplier = 1 + min(9, floor(chain / 5))`, so it caps at x10. `breakChain` resets it to x1.

## Conventions

- Keep the game in the single `index.html` unless the user asks for a split. Do not add a build system or dependencies without a clear reason.
- Use the existing naming style: `camelCase` for functions and variables, `UPPER_SNAKE_CASE` for constants, and `STORAGE_*` for localStorage keys (prefix `skyfighter.`).
- Keep rendering inside `draw()` and state changes inside `update()`. Respect the `reducedMotion` flag for any new shake, flash, or pulse effect.
- Respect `quality` when adding particles or other per-frame costs.
- Any new interactive control needs a keyboard path, an accessible label or `title`, and, where it changes state, a screen-reader announcement via `announce()`.
- Keep the game pausable and make sure timers and `dt`-based motion still behave after a pause.

## Git

- Development branch for this repo: `claude/gifted-tesla-l8h9v3`. Commit and push there.
- Do not open a pull request unless the user asks for one.
- Commit messages should be short and imperative, with a body when the change is non-trivial.
