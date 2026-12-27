# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** is a single-file, browser-based vertical shoot-em-up (Raiden-style). The whole game lives in `index.html`: markup, CSS, and one inline `<script>` IIFE. There is no build step, no bundler, no package.json, and no test suite. `README.md` is a placeholder.

## Repository layout

- `index.html` (~1670 lines) — the entire game.
  - Lines ~8–360: `<title>` and the inline `<style>` block (HUD, overlay, touch controls, reduced-motion styles).
  - Lines ~361–421: DOM skeleton (`#container`, `#gameCanvas`, `#hud`, `#bossBarWrap`, `#touchControls`, `#overlay`, etc.).
  - Lines ~422–1669: the game script, wrapped in `(function () { 'use strict'; ... })();`.
- `README.md` — placeholder text only.

## Running it

Open `index.html` directly in a browser, or serve the folder with any static server (e.g. `python3 -m http.server`). Nothing needs to be installed.

## Architecture of the game script

Sections appear in this order inside the IIFE:

1. **DOM lookups** — every element is grabbed once at the top by id.
2. **Storage keys** — `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` in `localStorage`.
3. **Adaptive performance** — `trackPerf(dt)` keeps a 45-frame rolling window and steps `quality` (0 full, 1 medium, 2 low) to disable shadow glow and similar effects when frames run slow.
4. **Config tables** — `DIFFICULTIES` (easy/normal/hard: spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six sky palettes cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses cycled by stage).
5. **Audio** — `ensureAudio()` lazily creates the Web Audio context (must run after a user gesture). `beep()` and `noiseBurst()` synthesize all sound effects; there are no audio files. `EXPLODE_SFX` maps enemy types to explosion sounds.
6. **HUD helpers** — hearts, bombs, combo pop, stage banner, screen shake, flash, mute/motion/difficulty toggles.
7. **Sizing** — fixed logical resolution `BASE_W × BASE_H = 480 × 720`, scaled to the viewport in `resize()`.
8. **Input** — keyboard (`keys` map keyed by `e.code`), mouse (move to steer, click to fire, `mouseTarget`), touch (virtual joystick on `#moveZone`, `#fireBtn`, `#bombBtn`).
9. **Game state** — `resetGame()` initialises the arrays (`bullets`, `enemies`, `enemyBullets`, `powerUps`, `particles`) and counters.
10. **Drawing primitives** — `drawPlane()`, `drawBossShip()`, `drawClouds()`.
11. **Spawning and combat** — `spawnEnemy()`, `spawnBoss()`, `maybeSpawnPowerUp()`, `spawnExplosion()`, `addScore()` (score multiplier with `breakChain()` reset), `useBomb()`, `fireWeapon()` (weapon levels), `applyPowerUp()`.
12. **Update loop** — `update(dt)` moves everything, handles collisions via `rectsOverlap()`, and advances stages.
13. **Boss patterns** — `BOSS_PATTERNS` is an array of bullet-pattern functions (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`). `updateBoss(dt)` drives them; `killBoss()` handles defeat.
14. **Game flow** — `loseLife()`, `endGame()`, `togglePause()`.
15. **Render** — `draw()` paints everything onto the 2D canvas in this order: background/clouds, aim reticle, player bullets, enemy bullets, enemies, boss, power-ups, particles.
16. **Main loop** — `loop(now)` clamps `dt` to 0.05 s, calls `trackPerf`, then `update` and `draw` while `running && !paused`. Started with `requestAnimationFrame(loop)`.

## Controls (keep the overlay hint in sync)

- Keyboard: Arrows / WASD move, Space fire, X or Shift bomb, P or Esc pause.
- Mouse: move to steer, click to fire.
- Touch: drag left zone to fly, tap FIRE, tap BOMB.

The on-screen hint lives in `#controlsHint` (index.html ~line 417). Update it whenever bindings change.

## Conventions

- **Keep it one file.** New code goes into the existing inline script and styles unless the user asks for a split. Do not add a build system or dependencies without being asked.
- **No external assets.** Graphics are drawn with canvas primitives and sound is synthesized with Web Audio. Do not introduce image or audio files or CDN links without a request.
- **Plain JavaScript, ES2015+ style** consistent with the file: `const`/`let`, arrow functions, `'use strict'` stays on.
- **Config over branching.** Tune difficulty, enemy stats, and boss stats through the existing tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than adding special cases.
- **Performance-sensitive draw code** should respect `quality` (skip `shadowBlur` when `quality > 0`) and `reducedMotion` (skip or soften shake/flash).
- **Accessibility hooks** already exist: `announce()` writes to the `#srLive` live region; `prefers-reduced-motion` is honored and can be toggled. Preserve them when changing HUD text or effects.
- **Persistence** uses only the four `skyfighter.*` localStorage keys. Wrap new storage access in the same pattern and keep key names namespaced.

## Verifying changes

There are no automated tests or linters configured. To verify:

1. Open `index.html` in a browser (or a static server) and check the console for errors.
2. Play through at least one stage transition and one boss fight after gameplay changes.
3. Check pause, mute, difficulty switching, and reduced-motion toggles if you touched those paths.
4. On a narrow viewport or with touch emulation, confirm the touch controls still respond.

Use a headless browser (Playwright is preinstalled in the cloud environment) for scripted checks when useful.

## Git

- Development branch for the cloud session: `claude/gifted-tesla-s5710r`.
- Commit messages: short imperative summary; the existing history uses sentences such as "Add Sky Fighter: ...".
- Do not open pull requests unless the user asks.
