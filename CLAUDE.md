# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single-file HTML5 canvas game.

- Everything lives in `index.html`: markup, CSS (`<style>`, ~lines 10–420), and JavaScript (`<script>`, starting ~line 422).
- `README.md` is a placeholder and has no setup instructions.
- There is no build step, package manager, bundler, test suite, or linter. Don't add one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- To check a change, load the page, press Start, and play. Test keyboard, and where relevant touch and mouse, since the UI has mobile controls.
- No automated tests exist. Verify behaviour in a real browser (the `run` skill or Playwright work well here).

## Code layout inside `index.html`

The script is one IIFE-style block of top-level functions and `const`/`let` state. Major sections, in order:

1. **Storage keys** (`STORAGE_*`): `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Reads at the top of the script (~lines 517–522) are currently unguarded. If you touch them, wrap `localStorage` access in try/catch so the game still runs when storage is blocked.
2. **Tuning constants**: `DIFFICULTIES` (spawn rates, enemy speed, enemy fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE = 18`, and `THEMES` (one sky/cloud/sun palette per stage, cycling).
3. **Audio**: `ensureAudio`, `beep`, `noiseBurst`, and the `sfx` object. Audio is created lazily on first user gesture.
4. **HUD**: `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`.
5. **Input**: keyboard (`keys[e.code]`), touch joystick (`joystickStart/Move/End`), fire and bomb buttons, and mouse/pointer on the canvas.
6. **Game state and lifecycle**: `resetGame`, `update(dt)`, `loseLife`, `endGame`, `togglePause`. Stage progression is driven by `stageKills` reaching `KILLS_PER_STAGE`, which then spawns a boss (`spawnBoss`, `updateBoss`, `killBoss`).
7. **Weapons and patterns**: `fireWeapon` (`vulcan` or `laser`, with `level` 1–3), `applyPowerUp`, and boss bullet patterns (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`).
8. **Rendering**: `draw()` and helpers (`drawPlane`, `drawBossShip`, `drawClouds`). Drawing is canvas-only, with no DOM sprites.
9. **Loop**: `loop(now)` runs on `requestAnimationFrame`, with `dt` clamped and a `trackPerf` hook.

### Coordinates and scaling

- The logical canvas is fixed at **480×720** (`BASE_W`, `BASE_H`). `resize()` scales the displayed size to fit the viewport (max 1.6×). All game logic uses logical coordinates, so don't use CSS pixels in game code.
- Pointer input is converted to logical space in `canvasPointFromEvent`.

### Accessibility and preferences

- `reducedMotion` disables or softens screen shake and similar effects. Respect it in any new visual effect.
- The mute toggle persists through `STORAGE_MUTE`.
- Pause is `P` or `Escape`. Bomb is `X` or `Shift`. Movement is arrows or `WASD`. Fire is `Space` or the fire button.

## Conventions

- Keep the game as a single self-contained file with no external network dependencies, so it still works offline and on static hosts.
- Match the existing style: 2-space indentation, single quotes in JS, `const`/`let` (no `var`), and small named helper functions.
- Keep game-balance changes in `DIFFICULTIES` or the constants block rather than scattering magic numbers.
- Changes to rendering should keep 60 fps on mid-range phones. Avoid allocating per-frame objects in hot paths such as `update` and `draw` where practical.
- Prefer minimal, targeted edits. Don't reformat unrelated code.

## Git

- Develop on the branch assigned for the session. Don't push to `main` without explicit permission.
- Commit messages should describe the gameplay or UI change in the first line.
- Don't create pull requests unless asked.
