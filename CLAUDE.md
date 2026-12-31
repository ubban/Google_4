# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static web project containing **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in a browser canvas.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`, ~lines 10–359), and JavaScript (`<script>`, ~lines 422–1667). |
| `README.md` | One-line project title. |

There is no build step, no package manager, no test suite, and no external assets. Audio is synthesized with the WebAudio API and graphics are drawn on a `<canvas>`.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Code layout inside `index.html`

The game script is a single IIFE (`(function () { 'use strict'; ... })();`). Everything is private to that closure; nothing is exposed on `window`.

Major sections, in file order:

1. **Setup & storage keys** – DOM lookups, `STORAGE_*` localStorage keys (`skyfighter.bestScore`, `.muted`, `.difficulty`, `.reducedMotion`), `announce()` for screen-reader text via `#srLive`.
2. **Adaptive performance** – `trackPerf()` averages frame time over 45 frames and steps a `quality` level (0–2) up or down.
3. **Config tables** – `DIFFICULTIES` (easy/normal/hard: spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six sky palettes cycled per stage), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (six bosses cycled by stage).
4. **Motion & audio** – reduced-motion toggle; `ensureAudio()`, `beep()`, `noiseBurst()`, and the `sfx` object (all sounds are synthesized, nothing is loaded).
5. **HUD helpers** – `renderHearts`, `renderBombs`, hit/bomb flashes, combo pop, stage banner, screen shake.
6. **Input** – keyboard (`keys` map on `keydown`/`keyup`), mouse (`mouseTarget`), and touch (virtual joystick in `#moveZone`, `FIRE` and `BOMB` buttons).
7. **Game state & lifecycle** – `resetGame()`, `update(dt)` (per-frame simulation), `loseLife()`, `endGame()`, `togglePause()`.
8. **Weapons & power-ups** – `fireWeapon()` (VULCAN spread or LASER lanes, levels 1–3), `applyPowerUp()` (`life`, `bomb`, `weapon`), `maybeSpawnPowerUp()` drop odds (≈6% life, 8% bomb, 20% weapon).
9. **Bosses** – `spawnBoss()`, `updateBoss()`, `killBoss()`, and the `BOSS_PATTERNS` array of bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring).
10. **Rendering** – `draw()` and helpers (`drawPlane`, `drawBossShip`, `drawClouds`) on the 2D context.
11. **Main loop** – `loop(now)` clamps `dt` to 50 ms, runs `update` and `draw` only while running and not paused, then calls `requestAnimationFrame`.

Canvas is sized by `resize()` against a logical `BASE_W × BASE_H` of 480 × 720.

## Gameplay rules worth knowing

- Lives, bombs, and difficulty come from `DIFFICULTIES[difficulty]`; the player is invulnerable for 1.5 s after losing a life.
- A boss spawns after `KILLS_PER_STAGE` (18) kills in a stage. Defeating it advances to the next stage. The boss comes from `BOSSES[(stage - 1) % 6]` and the sky theme from `THEMES[(stage - 1) % 6]`.
- Score uses a chain multiplier that resets through `breakChain()`, which is also called when the player is hit.
- The best score persists in `localStorage` under `skyfighter.bestScore` and updates only in `endGame()`.

## Conventions

- Keep the project dependency-free: no npm packages, bundlers, or external CDN scripts unless the user asks for them.
- Keep the game in a single self-contained `index.html` unless the user asks to split it. Keep new CSS in the existing `<style>` block and new JS inside the existing IIFE.
- Use the existing naming style: `camelCase` for functions and variables, `UPPER_SNAKE_CASE` for constant tables and storage keys.
- Use the `sfx.*` helpers for any new sound effect rather than adding audio files.
- Respect the reduced-motion setting: effects that shake the screen or flash should go through `screenShake()` / `flashHit()` / `flashBomb()` so they honor `reducedMotion`.
- Keep UI text accessible: announce important state changes through `announce()`.

## Verifying changes

There are no automated tests. After editing `index.html`:

1. Load the page in a browser and check the browser console for errors.
2. Start a game and check movement (keyboard and mouse), firing, bombs, pause (`P`/`Esc`), and game over.
3. Check that the difficulty buttons, mute, and reduced-motion toggles persist across a reload.
4. For touch changes, test with device emulation or a touch-enabled browser.

## Git

- Development branch for automated work: `claude/gifted-tesla-bverff`.
- Commit messages should be short and imperative, for example `Add boss telegraph for WRAITH`.
