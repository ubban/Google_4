# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser on an HTML5 canvas.

- `index.html` — the entire game: markup, CSS, and JavaScript in one file (~1,670 lines).
- `README.md` — minimal project readme.

There is no build step, package manager, bundler, linter, or test suite. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```sh
python3 -m http.server 8000   # then visit http://localhost:8000/index.html
```

## Code layout (`index.html`)

- **CSS** (~lines 10–360): layout, HUD, overlays, touch controls, and the `reduced-motion` body class.
- **Markup** (~lines 363–421): `#gameCanvas`, HUD elements (score, best, multiplier, weapon, hearts, bombs), the start/pause/game-over `#overlay`, mute/motion/pause buttons, and touch controls (`#moveZone` joystick, `#fireBtn`, `#bombBtn`).
- **Script** (starts ~line 422): a single IIFE with `'use strict'`. Everything is scoped inside it; there are no globals.
  - Config tables: `DIFFICULTIES`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`, `KILLS_PER_STAGE` (18).
  - Audio: Web Audio helpers `ensureAudio`, `beep`, `noiseBurst`, and the `sfx` set. `EXPLODE_SFX` maps enemy types to sounds.
  - Game state and loop: `resetGame`, `update(dt)`, `draw()`, `loop(now)` driven by `requestAnimationFrame`.
  - Input: keyboard (`keys` map), mouse/pointer on the canvas, and touch joystick/buttons.
  - Entities: `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, `fireRadial` / `fireAimedSpread` / `fireHomingSeeded` and other boss pattern helpers, `updateBoss`, `killBoss`.
  - Lifecycle: `loseLife`, `endGame`, `togglePause`.

## Game rules and tuning

- **Difficulty** (`DIFFICULTIES`): `easy`, `normal` (default), `hard`. Each sets spawn rate, enemy speed, enemy shot chance, starting lives, bombs, and boss HP multiplier.
- **Enemies**: `grunt` (1 HP), `interceptor` (fast, weaving, 1 HP), `tank` (4 HP, from stage 2).
- **Stages**: advance after `KILLS_PER_STAGE` kills, which triggers a boss. Each stage cycles through the `THEMES` palettes and `BOSSES`.
- **Power-ups** (`maybeSpawnPowerUp`): roughly 6% extra life, 8% bomb, 20% weapon upgrade. Weapon power-ups raise the level to 3, then toggle between `vulcan` and `laser`.
- **Scoring**: base points per enemy type, multiplied by a kill-chain combo. `breakChain` resets the chain when the chain timer expires or the player loses a life.
- **Adaptive quality**: `trackPerf` steps a `quality` level (0 full, 1 medium, 2 low) down when average frame time is slow and back up when it is fast. It scales glow (`shadowBlur`) and particle counts.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | Arrow keys or WASD | Left joystick |
| Fire | Space (hold) | Fire button |
| Bomb | X or Shift | Bomb button |
| Pause | P or Escape | Pause button |
| Mute | Mute button | Mute button |

Mouse movement and click-to-fire also work on the canvas.

## Persistence

The game uses `localStorage` under these keys. Keep them stable, because they hold players' saved state:

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

Reduced motion defaults to the `prefers-reduced-motion` media query until the player sets it.

## Conventions

- Keep the project a single self-contained `index.html` unless the user asks for a restructure. Do not introduce external dependencies or CDN scripts.
- Preserve the IIFE and `'use strict'` wrapper. Keep new state inside it.
- Use the existing `dt`-based update model (`update(dt)`) for movement and timers, so behavior stays frame-rate independent.
- When changing tuning values, edit the config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding numbers in logic.
- Any new UI text should be reflected in the `announce()` / `srLive` live region when it conveys game state, to keep screen-reader support.
- Keep touch and keyboard paths in parity when adding a control.

## Verification

With no test suite, verify changes by loading `index.html` in a browser and playing through: start, movement and firing, a power-up pickup, a bomb, a stage clear into a boss, pause/resume, game over, and a best-score update after reload. Check the browser console for errors. For touch changes, test with device emulation.
