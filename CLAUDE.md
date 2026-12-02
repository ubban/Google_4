# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game lives in one file, `index.html` (~1,670 lines), with inline CSS in `<style>` and inline JavaScript in a single `<script>` block (an IIFE that starts near line 422).

Files:

- `index.html` — the whole game (markup, styles, and logic).
- `README.md` — a one-line title only.

There is no `package.json`, build step, bundler, test suite, or linter. Do not introduce any of these unless asked.

## Running and verifying

- **Run:** open `index.html` directly in a browser, or serve the folder with any static server (for example `python3 -m http.server`).
- **Syntax check** the inline script without a browser:
  ```bash
  awk '/<script>/{f=1;next}/<\/script>/{f=0}f' index.html > /tmp/game.js && node --check /tmp/game.js
  ```
  (Under this environment, write the temp file to the session scratchpad rather than `/tmp`.)
- **Behavioral checks:** there are no automated tests. For gameplay or rendering changes, load the page in a browser and play through the affected path (menu → start → the changed behavior, including pause and game over).

## Architecture of `index.html`

Everything is in one scope. Key areas, roughly in file order:

| Area | What it holds |
|---|---|
| `<style>` | HUD layout, hearts/bombs display, vignette, `heartBeat` animation, dark `color-scheme`. |
| Config constants | `STORAGE_*` keys (localStorage), `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`. |
| Persistence | Best score, mute, difficulty, and reduced-motion settings, all read/written through `localStorage`. |
| Audio | Lazy `AudioContext` via `ensureAudio()`; `beep()` and `noiseBurst()` synthesize all sound effects, panned with `panFor()`. |
| Input | Keyboard (`keydown`/`keyup` into `keys[e.code]`), touch joystick plus fire/bomb buttons, and mouse aiming on the canvas. |
| Layout | `resize()` scales a fixed `BASE_W × BASE_H` (480 × 720) logical canvas to the viewport. |
| Game state | Top-level `let` variables (`score`, `lives`, `stage`, `chain`, `multiplier`, `player`, arrays of bullets/enemies, and so on). `resetGame()` reinitializes them. |
| Spawning & combat | `spawnEnemy()`, `spawnBoss()`, `fireWeapon()`, `useBomb()`, `maybeSpawnPowerUp()`, `applyPowerUp()`. |
| Bosses | `BOSS_PATTERNS` (radial, spread, column, spiral, cross, homing, double-ring bullet patterns) driven by `updateBoss()`; `killBoss()` advances the stage. |
| Rendering | `drawPlane()`, `drawBossShip()`, `drawClouds()`, and `draw()` (which also applies screen shake and the damage vignette). |
| Loop | `update(dt)` for logic, `draw()` for rendering, `loop(now)` as the `requestAnimationFrame` driver. `dt` is clamped to 50 ms. |
| Adaptive quality | `trackPerf()` lowers the `quality` level (full / medium / low) when frame times are poor. |

### Controls

- **Keyboard:** arrows/WASD to move, Space to fire, `X` / Shift to bomb, `P` / Escape to pause.
- **Touch:** left-side joystick, fire and bomb buttons.
- **Mouse:** move to steer, press and hold to fire.

### Accessibility and UX conventions

- `announce()` writes to a live region for screen readers. Keep it in sync with any new status change.
- Respect the reduced-motion setting: gate new screen shake, flashes, or animations behind `reducedMotion`.
- Keep the HUD usable at phone width. It uses `clamp()` font sizing and wraps with `flex-wrap`.

## Conventions

- **Single file:** keep CSS, markup, and JS in `index.html` unless the user asks for a split. Do not add external scripts, fonts, or CDN dependencies without asking.
- **No new tooling:** no frameworks, package managers, or build steps.
- **Style:** match the existing code, which uses 2-space indentation, single quotes, `const`/`let`, and arrow functions for handlers. Constants are `UPPER_SNAKE_CASE`.
- **Game tuning** lives in the config constants (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`). Prefer changing those values over hard-coding numbers into logic.
- **Persistence keys** are namespaced `skyfighter.*`. Keep that prefix for any new stored setting.
- **Security:** the page has no backend and stores only local preferences and the best score. Do not add network calls, `eval`, or `innerHTML` built from untrusted data.

## Git

- Development branch for this repo: `claude/gifted-tesla-3fr1dh`. Push there with `git push -u origin <branch>`.
- Do not open a pull request unless the user asks.
- Commit messages are imperative and short, for example `Add Sky Fighter: ...`.
