# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs as a single-page HTML5 canvas app. The entire game — markup, CSS, and JavaScript — lives in `index.html`. There is no build step, no bundler, no package manager, and no test suite.

Files:

- `index.html` — the complete game (≈58 KB). Inline `<style>` at roughly lines 10–421; a single IIFE `<script>` starts at roughly line 422.
- `README.md` — minimal project stub.

## Running and verifying changes

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by playing the game in a browser, checking both desktop (keyboard) and touch layouts, and watching the console for errors.
- Keep it dependency-free: do not add external libraries, CDNs, or a build pipeline unless the user explicitly asks.

## Architecture (inside `index.html`)

The script is one `(function () { 'use strict'; ... })()` closure, so nothing is exposed globally. Key sections, in order of appearance:

1. **DOM references** — cached `getElementById` lookups at the top of the IIFE.
2. **Storage keys** — `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Changing these breaks saved player data; treat them as a public contract.
3. **Adaptive quality** — `trackPerf` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low) to keep the game responsive.
4. **Configuration tables**
   - `DIFFICULTIES` — `easy` / `normal` / `hard`: spawn rates, enemy speed, enemy shoot chance, starting lives, starting bombs, boss HP multiplier.
   - `KILLS_PER_STAGE` — kills required to advance a stage.
   - `THEMES` — six sky palettes cycled per stage.
   - `ENEMY_TYPES` — `grunt`, `interceptor` (weaving), `tank` (4 HP, appears from stage 2).
   - `BOSSES` — six boss designs, selected by `(stage - 1) % BOSSES.length`, each with an HP multiplier.
5. **Audio** — a lazily created `AudioContext` (`ensureAudio`), with `beep` and `noiseBurst` primitives and a `sfx` object. Audio is muted via the stored preference.
6. **Rendering helpers** — `drawPlane`, `drawBossShip`, `drawClouds`, `draw`, plus particle/explosion and screen-shake effects.
7. **Game state and loop** — `resetGame`, `update(dt)`, `loop(now)`. Movement, firing, collisions, power-ups, and stage progression all happen in `update`.
8. **Weapons and bombs** — `fireWeapon` (Vulcan / Laser, up to 3 power levels), `useBomb` (limited smart bombs that clear the screen and damage bosses).
9. **Boss patterns** — `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring) driven by `updateBoss`; `killBoss` and `spawnBoss` manage the stage boss.
10. **Power-ups** — `maybeSpawnPowerUp` drops `life`, `bomb`, or `weapon` pickups; `applyPowerUp` applies them.
11. **Input** — keyboard, mouse, and touch handlers (virtual joystick plus fire/bomb buttons) are registered near the end of the IIFE.

### Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | Arrow keys or WASD | Joystick (left zone) |
| Fire | Space (hold) | Fire button |
| Bomb | X or Shift | Bomb button |
| Pause | P or Esc | Pause button |

Mouse also controls the ship on the canvas, and mouse-down fires.

## Conventions

- **Single file.** Add new CSS to the `<style>` block and new JS inside the existing IIFE. Do not split files unless the user asks.
- **Plain ES2017+ JavaScript.** No modules, no transpilation. Keep the existing style: `const`/`let`, arrow functions, 2-space indentation, single quotes.
- **Tuning lives in the config tables.** Prefer editing `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, or `THEMES` over hard-coding magic numbers in update logic.
- **Respect the accessibility hooks.** Honour `reducedMotion` for new visual effects (screen shake, flashes, pulses), and announce important state changes through `announce()` so they reach the screen-reader live region.
- **Keep the mobile layout working.** Canvas sizing is handled by `resize()` against `BASE_W = 480` × `BASE_H = 720`; new HUD elements must not overflow the `#hud` flex row on narrow screens.
- **Preserve the stored-key names and the `skyfighter.*` prefix** so existing players keep their best score and settings.

## Git

- Development happens on the feature branch named in the session; do not push to other branches without explicit permission.
- Commit messages: short imperative summary line, followed by a body describing the gameplay or UI change when non-trivial.
- Do not commit secrets or local tooling files (none are expected in this repo).
