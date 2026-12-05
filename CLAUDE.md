# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas game.

- `index.html` — the entire game: inline `<style>`, markup, and one inline `<script>` (an IIFE with `'use strict'`). There are no external dependencies, no bundler, and no build step.
- `README.md` — minimal project README.

There is no `package.json`, no test suite, and no linter configured. To run the game, open `index.html` in a browser (or serve the directory with any static file server).

## Repository layout

| Path | Purpose |
| --- | --- |
| `index.html` | Full game: HUD/overlay markup (top of file), CSS, and game logic |
| `README.md` | Project title |
| `CLAUDE.md` | This file |

Inside `index.html`'s script, the code is organized into commented sections, roughly in this order:

1. DOM lookups and storage keys (`STORAGE_*`)
2. Adaptive performance (`quality`, `trackPerf`)
3. Config tables: `DIFFICULTIES`, `THEMES`, `ENEMY_TYPES`, `BOSSES`
4. Audio (`ensureAudio`, `beep`, `noiseBurst`, `sfx`)
5. HUD helpers and effects (hearts, bombs, combo pop, stage banner, screen shake)
6. Resize / canvas scaling (`BASE_W = 480`, `BASE_H = 720`)
7. Input: keyboard, touch joystick, fire/bomb buttons, mouse steering
8. Game state and lifecycle (`resetGame`, `loseLife`, `endGame`, `togglePause`)
9. Entities and weapons: `spawnEnemy`, `spawnBoss`, `fireWeapon`, `useBomb`, `applyPowerUp`
10. Boss attack patterns (`BOSS_PATTERNS`, `updateBoss`, `killBoss`)
11. Rendering (`drawPlane`, `drawBossShip`, `draw`) and the main `loop(now)`

## Game design facts to preserve

- **Difficulty** (`DIFFICULTIES`): `easy`, `normal` (default), `hard`. Each sets spawn rate, enemy speed, enemy fire chance, starting lives, starting bombs, and a boss HP multiplier.
- **Stages**: a stage ends after `KILLS_PER_STAGE` (18) kills, then a boss spawns after a short delay. Boss selection is `BOSSES[(stage - 1) % BOSSES.length]`, and each boss has its own entry in `BOSS_PATTERNS` (same index order).
- **Enemies**: `grunt` (stage 1+), `interceptor` (stage 1+, weaves), `tank` (stage 2+, 4 HP).
- **Weapons**: `vulcan` and `laser`, each with 3 power levels. Picking up a weapon power-up at max level switches weapon and resets the level to 1.
- **Power-ups**: `life` (up to `maxLives`), `bomb` (up to `maxBombs`), `weapon`.
- **Bombs** clear the screen and damage bosses. Limited per run by difficulty.
- **Score**: base values come from `ENEMY_TYPES[...].score` (via `addScore`), multiplied by a kill-chain multiplier. `breakChain()` resets the chain and multiplier, and runs when the chain timer expires or the player is hit/dies.
- **Themes**: `THEMES` cycles the sky palette per stage.

## Controls (keep the in-game hint in sync)

The hint text lives in `#controlsHint` in `index.html`.

- Move: Arrow keys / WASD, or mouse movement over the canvas
- Fire: Space, or hold the mouse button (`firing` flag)
- Bomb: X or Shift
- Pause: P or Esc
- Touch: left-side joystick drag to fly, FIRE and BOMB buttons on the right

Keyboard and joystick input take priority when active so they do not fight.

## Persistence and accessibility

`localStorage` keys (all prefixed `skyfighter.`):

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion` — falls back to `prefers-reduced-motion` when unset

Reduced motion dampens screen shake (`screenShake`) and skips the hit/bomb flash effects. Screen-reader announcements go through the `announce()` helper into the `#srLive` live region. Keep reads and writes to `localStorage` defensive. Browsers can throw on access in private or restricted contexts.

## Conventions for changes

- Keep the game as a single self-contained HTML file unless the user asks for a split. Do not add a build step or external runtime dependencies without a clear reason.
- Tune gameplay by editing the config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`) rather than hard-coding numbers in logic.
- Use `dt`-based movement in `update(dt)`. Do not tie movement to frame count.
- Gate any new visual flourish that causes motion behind `reducedMotion`.
- Keep layout working at phone width. The page uses `touch-action: none`, and the canvas scales to `BASE_W × BASE_H` via `resize()`.
- Rendering uses the 2D canvas context only. Do not introduce WebGL or DOM-based game objects without discussion.

## Verifying changes

There are no automated tests. After editing `index.html`:

1. Open the file in a browser, or serve it locally, and check the browser console for errors.
2. Play through at least one stage transition and one boss fight to exercise the boss patterns and stage banner.
3. Check touch controls with device emulation, and check keyboard controls on desktop.
4. Confirm pause (P/Esc), mute, and difficulty selection still persist across reloads.

## Git

- Development branch for this repo: `claude/gifted-tesla-ck1xua`.
- Commit messages should be short and describe the gameplay or UI change.
