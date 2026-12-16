# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in a browser canvas.

| Path | Purpose |
| --- | --- |
| `index.html` | The whole game: markup, CSS, and JavaScript in one self-contained file (~1,670 lines). |
| `README.md` | Placeholder README (title and a stray timestamp). No setup instructions yet. |

There is no `package.json`, bundler, framework, test suite, linter, or CI configuration. Do not invent build or test commands. If you add tooling, document the real commands here.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static file server, for example `python3 -m http.server` from the repo root. No install step is needed.

## Structure of `index.html`

- **`<head>`**: viewport meta set to lock zoom (`maximum-scale=1, user-scalable=no`), theme color, and description.
- **`<style>`** (about lines 10–362): HUD, overlay card, touch controls, and responsive layout.
- **Markup** (about lines 363–421): a single `<canvas id="gameCanvas">`, HUD elements (score, best, multiplier, weapon, hearts, bombs, boss bar), overlay with difficulty buttons and start button, touch controls (joystick zone, FIRE, BOMB), and an `aria-live` region for screen readers.
- **`<script>`** (starts at line 422): one IIFE with `'use strict'`. Nothing is exported and no globals are created.

Within the script, the main sections are:

| Section | Roughly what it does |
| --- | --- |
| Config constants | `DIFFICULTIES` (spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six sky palettes that cycle by stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses with colors and HP multiplier). |
| Persistence | `localStorage` keys prefixed `skyfighter.`: best score, mute, difficulty, reduced motion. |
| Adaptive quality | `trackPerf` samples frame times and steps a `quality` level (0–2) up or down to keep the frame rate up. |
| Audio | Lazily created Web Audio context (`ensureAudio`), with `beep` and `noiseBurst` helpers and a `sfx` set. Muting is persisted. |
| Input | Keyboard (arrows/WASD to move, Space to fire, X or Shift for bomb, P or Esc to pause), mouse (steer and click to fire), and touch (joystick zone, FIRE, BOMB). |
| Game state | `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `addScore` with a combo multiplier (`breakChain`), `useBomb`, `fireWeapon`, `applyPowerUp`, `loseLife`, `endGame`, `togglePause`. |
| Boss attacks | `BOSS_PATTERNS` and the `fire*` helpers (radial, aimed spread, columns, spiral, cross, homing, double ring). `updateBoss` and `killBoss` manage phases. |
| Rendering | `draw()` renders everything to the canvas. `drawPlane`, `drawBossShip`, and `drawClouds` are helpers. The canvas is scaled to a 480×720 base (`BASE_W`, `BASE_H`) in `resize()`. |
| Main loop | `loop(now)` clamps `dt` to 50 ms, updates and draws only while running and not paused, then calls `requestAnimationFrame`. |

## Conventions

- **Single file.** Keep the game in `index.html` unless there is a clear reason to split it. If you do split it, update this file to match.
- **Plain JavaScript, no dependencies.** Do not add libraries or a build step without asking.
- **Keep the IIFE.** Game logic lives inside the existing `(function () { ... })()`. Do not leak new globals.
- **Time-based movement.** Update functions take `dt` in seconds. Scale any new movement or timers by `dt`, not by frame count.
- **Use the existing config tables.** Add enemy, boss, theme, or difficulty values to the constant tables near the top of the script rather than hard-coding them in logic.
- **Accessibility and motion.** Respect the reduced-motion setting (`reducedMotion`, which defaults to the `prefers-reduced-motion` media query). Screen shake, flashes, and pulses must check it. Announce important state changes through `announce()` so screen readers hear them.
- **Mobile-first layout.** The page locks zoom and uses touch controls. Test any HUD or layout change at phone width.
- **Keep the visual style.** CSS lives in the `<style>` block and uses literal color values (no CSS custom properties). Reuse the colors already in the file.

## Verifying changes

There are no automated tests. For changes to the game, open `index.html` in a browser and check, at minimum:

1. The game starts from the overlay, and both difficulty buttons work.
2. Movement and firing work with keyboard, mouse, and (if possible) touch.
3. Bombs, pause, mute, and reduced-motion toggles still work.
4. Reaching a stage boss and beating it does not throw an error. Check the browser console.
5. The best score persists after a reload (`skyfighter.bestScore`).

## Git

- Development branch: `claude/gifted-tesla-g1130u`. Push there. Do not push to `main` without explicit permission.
- Write commit messages in the imperative mood and describe the gameplay or code change, not the file.
- Do not open a pull request unless the user asks for one.
