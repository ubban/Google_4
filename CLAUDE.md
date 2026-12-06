# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A single-page browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up rendered on a `<canvas>`. The whole game lives in one file, `index.html` (~1,670 lines: inline `<style>` at the top, one inline `<script>` IIFE at the bottom). `README.md` is a one-line title and holds no further documentation.

There is no build step, no package manager, no bundler, no test suite, and no linter configuration. Nothing needs installing.

## Running it

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`) and visit it.
- Verify changes by running the game in a browser and playing the affected feature. There are no automated tests to run.

## Repository layout

```
index.html   # the entire game: HTML overlay + CSS + JS
README.md    # title only
```

Inside `index.html`, the script is structured as follows (approximate line numbers):

- **Overlay markup** (~L380–420): title screen, stats row, difficulty buttons (`.diffBtn`, `data-diff`), `#startBtn`, controls hint.
- **Persistence keys** (~L463–466): `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`, all in `localStorage`.
- **Adaptive quality** (~L474): `quality` (0 full / 1 medium / 2 low) driven by `trackPerf(dt)`.
- **Tuning tables** (~L485–516): `DIFFICULTIES` (easy/normal/hard: spawn rate, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (background palettes cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled by stage).
- **Audio** (~L543–680): lazily created `AudioContext` via `ensureAudio()`, synthesized SFX via `beep()` and `noiseBurst()`.
- **HUD and feedback** (~L680–760): hearts/bombs rendering, hit/bomb flashes, combo pop, stage banner, screen shake, mute and difficulty setters.
- **Canvas sizing** (~L753): `BASE_W = 480`, `BASE_H = 720`, scaled by `resize()`.
- **Input** (~L769–850): keyboard (`keys[e.code]`), mouse (`canvasPointFromEvent`), touch joystick (`joystickStart/Move/End`), and the fire/bomb buttons.
- **Game state and entities** (~L865–1150): `resetGame()`, drawing (`drawPlane`, `drawBossShip`), spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), scoring/chain/multiplier (`addScore`, `breakChain`), `useBomb`, `fireWeapon`.
- **Main update** (~L1148): `update(dt)` advances the simulation.
- **Power-ups and boss attack patterns** (~L1304–1370+): `applyPowerUp` (types: `weapon`, `vulcan`, `laser`, `bomb`, `life`) and the `fire*` pattern helpers (radial, aimed spread, columns, spiral, cross, homing, double ring).
- **Loop**: `requestAnimationFrame(loop)` (~L1652–1665).

## Conventions

- Keep the file self-contained: no external scripts, stylesheets, or network requests. Existing code uses only `localStorage` and the Web Audio API.
- Tunable numbers belong in the constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`), not scattered through logic.
- Wrap `localStorage` access in try/catch if you add new reads or writes; some browsers throw in private mode or with blocked storage. The current code does not guard it, so match the existing style only where a guard is genuinely unnecessary.
- The page is mobile-aware: it uses `touch-action: none`, `viewport-fit=cover`, safe-area insets, and `clamp()` font sizes. Keep layout changes working at phone width with no horizontal scroll.
- Respect the reduced-motion setting (`skyfighter.reducedMotion`) when adding screen shake, flashes, or other motion effects.
- Strict mode is on (`'use strict'`); keep new code compatible with it.

## Making changes

- Keep edits small and local to the relevant section of `index.html`.
- After a change, load the page and exercise the affected path (start a game, change difficulty, fire, bomb, pause, game over) rather than assuming it works.
- Commit and push only when asked. Development for this task goes on the branch the session specifies.
