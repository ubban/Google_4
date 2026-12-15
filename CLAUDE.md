# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser as a single self-contained HTML5 canvas app.

- `index.html` — the entire game: inline `<style>`, markup, and one inline `<script>` (an IIFE with `'use strict'`). There is no build step, no bundler, and no external dependencies.
- `README.md` — minimal placeholder.

There is no `package.json`, test suite, linter, or CI configuration in the repo.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, e.g.:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/
```

No install step is needed.

## Code structure (inside `index.html`)

The script is organized roughly in this order:

1. **DOM references** — `getElementById` lookups for HUD, overlay, touch controls, and buttons.
2. **Constants** — `STORAGE_*` localStorage keys (prefixed `skyfighter.`), `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`.
3. **Persisted state** — best score, mute, difficulty, and reduced-motion preference, loaded from and saved to `localStorage`.
4. **Audio** — `ensureAudio()`, `beep()`, `noiseBurst()`, and `panFor()`, all built on the Web Audio API. Audio is initialized lazily on the first user gesture.
5. **HUD / effects** — `renderHearts`, `renderBombs`, `flashHit`, `showComboPop`, `showStageBanner`, `screenShake`.
6. **Input** — keyboard listeners on `window`, a touch joystick and fire/bomb buttons, and mouse steering and firing on the canvas.
7. **Game state and flow** — `resetGame`, `update(dt)`, `endGame`, `togglePause`, `loseLife`, `killBoss`, and `useBomb`.
8. **Weapons and enemies** — `fireWeapon`, `spawnEnemy`, `spawnBoss`, `applyPowerUp`, and the boss attack pattern functions (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`).
9. **Rendering** — `draw()` plus helpers such as `drawPlane`, `drawBossShip`, and `drawClouds`.
10. **Main loop** — `loop(now)` driven by `requestAnimationFrame`, with a `dt` clamp and `trackPerf` for performance monitoring.

The canvas uses a fixed logical resolution of **480 × 720** (`BASE_W`, `BASE_H`) and is scaled to fit the viewport in `resize()`.

## Game rules worth knowing

- **Difficulty** (`DIFFICULTIES`): `easy`, `normal` (default), and `hard` differ in spawn rate, enemy speed, enemy fire chance, starting lives, starting bombs, and boss HP multiplier. Changing a value there changes balance for that mode only.
- **Stages**: each stage ends after `KILLS_PER_STAGE` (18) kills, then a boss spawns. Stage banners and the boss health bar are part of the HUD.
- **Scoring**: a kill-chain multiplier (`addScore`, `breakChain`) rewards consecutive kills.
- **Power-ups** can raise weapon level (3 levels), restore a life, or add a bomb, capped at `maxLives` and `maxBombs`.
- **Best score** is persisted under `skyfighter.bestScore`.

## Controls

| Action | Desktop | Mobile |
| --- | --- | --- |
| Move | Arrow keys or WASD; mouse on canvas | Drag the left joystick |
| Fire | Space (hold) or mouse button | FIRE button |
| Bomb | X or Shift | BOMB button |
| Pause | P or Esc | — |

## Conventions

- **Keep it a single file.** The game is deliberately self-contained. Do not split out modules, add a build step, or introduce npm dependencies unless the user asks for that change.
- **Match the existing style.** The code uses 2-space indentation, `const`/`let`, arrow functions for event handlers, and small named helper functions. Keep new code consistent with it.
- **Use `dt`-based timing** in `update()` so gameplay does not depend on frame rate.
- **Respect the reduced-motion and mute preferences** when adding new visual effects or sounds. Route effects through the existing helpers (`screenShake`, `flashHit`, `beep`, `noiseBurst`) so those settings keep working.
- **Keep touch and keyboard controls in sync.** New actions should be reachable on both desktop and mobile, and should be mentioned in `#controlsHint` when they are user-facing.
- **Preserve mobile layout.** The HUD and canvas must work at phone width. Test any layout change at a small viewport.
- **Persist settings through `localStorage` with the `skyfighter.` prefix**, and wrap storage access so the game still runs if storage is unavailable.

## Verifying changes

There are no automated tests. To verify a change:

1. Open `index.html` in a browser (or serve it locally).
2. Play through at least one full stage, including the boss, on the affected difficulty.
3. Check the pause, mute, difficulty, and reduced-motion toggles if the change touches them.
4. For UI or input changes, check both a desktop viewport and a narrow mobile viewport, and test touch controls where possible.
5. Check the browser console for errors.

## Git

- Development branch: `claude/gifted-tesla-xw85vd`. Do not push to other branches without explicit permission.
- Write commit messages in the imperative mood with a short summary line, followed by a body that explains the change when it is not obvious from the diff.
