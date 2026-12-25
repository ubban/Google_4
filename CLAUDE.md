# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs in the browser. The entire game (HTML, CSS, and JavaScript) lives in a single file, `index.html`. There is no build step, no package manager, no bundler, and no test suite.

Files:

- `index.html` — the whole game (~1,670 lines): markup, a `<style>` block, and one IIFE `<script>` block.
- `README.md` — minimal project readme.
- `CLAUDE.md` — this file.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`). No install step is required.

## Development workflow

- Edit `index.html` directly. Keep everything in that one file unless the user asks for a split.
- There are no automated tests or linters configured. Verify changes by loading the game in a browser and playing through the affected behavior. For a headless check, Playwright with the pre-installed Chromium works (see the environment notes), but none is committed to the repo.
- Keep the game dependency-free: no external scripts, fonts, or CDNs. Audio is synthesized with the Web Audio API.
- Preserve the `(function () { 'use strict'; ... })();` wrapper. Game state is kept in module-level `let` variables inside that IIFE, not on `window`.

## Code layout inside `index.html`

The script is organized in roughly this order. Search for the function name to jump to it.

| Area | Key identifiers |
| --- | --- |
| DOM references | `canvas`, `overlay`, `hud` elements, `touchControls` |
| Persistence keys | `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (all prefixed `skyfighter.`) |
| Adaptive quality | `trackPerf`, `quality` (0 full, 1 medium, 2 low) |
| Difficulty table | `DIFFICULTIES` (easy / normal / hard: spawn rate, enemy speed, shoot chance, lives, bombs, boss HP multiplier) |
| Stage content | `KILLS_PER_STAGE` (18), `THEMES` (6 sky palettes cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (6 bosses) |
| Audio | `ensureAudio`, `beep`, `noiseBurst`, `sfx.*`, `EXPLODE_SFX` |
| HUD rendering | `renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `flashHit`, `flashBomb`, `screenShake` |
| Input | keyboard handlers, `joystickStart/Move/End`, `canvasPointFromEvent`, touch and mouse listeners |
| Game state | `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `useBomb`, `fireWeapon`, `addScore`, `breakChain` |
| Boss attacks | `BOSS_PATTERNS` (one array of attack functions per boss), `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`, `updateBoss`, `killBoss` |
| Lifecycle | `loseLife`, `endGame`, `togglePause` |
| Rendering | `drawPlane`, `drawBossShip`, `drawClouds`, `draw()` |
| Main loop | `loop(now)` is driven by `requestAnimationFrame`; `dt` is clamped to 0.05 s |

## Game rules (reference)

- **Controls.** Keyboard: arrow keys or WASD to move, Space to fire, `X` / Shift for a smart bomb, `P` / Escape to pause. Mouse: move the pointer over the canvas; press on the canvas to fire. Touch: virtual joystick, fire button, and bomb button.
- **Lives and bombs** come from the selected difficulty. Hearts show lives; bomb icons show stock. Pickups can add a life, a bomb, or a weapon upgrade.
- **Weapons.** Two types: `vulcan` (spread shot) and `laser` (piercing beams). Each has levels 1–3. A weapon pickup raises the level; past level 3 it swaps to the other weapon type and resets to level 1.
- **Bombs** clear all enemy bullets and enemies on screen and deal 24 damage to the boss.
- **Combo chain** multiplies score. It is broken by `breakChain()`, which runs when the chain timer expires or the player loses a life (`loseLife`).
- **Stages.** After `KILLS_PER_STAGE` kills, a boss is spawned (about 1.2 s later). Defeating it (`killBoss`) increments `stage` and resets the kill count. Bosses cycle through `BOSSES` and `BOSS_PATTERNS` by stage. Tanks appear from stage 2.
- **Best score** is saved in `localStorage` under `skyfighter.bestScore`.

## Conventions

- Use plain DOM and Canvas 2D APIs. Do not introduce frameworks or build tooling without an explicit request.
- Keep magic numbers in the named tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than scattering them through logic.
- Respect the existing accessibility features when changing visuals or motion: the reduced-motion toggle (`reduced-motion` body class, `STORAGE_REDUCED`), the screen-reader live region (`announce()` writes to `srLive`), and the mute toggle.
- Any new persisted setting should use the `skyfighter.` key prefix.
- Keep the game responsive: canvas sizing is handled in `resize()` against `BASE_W` × `BASE_H` (480 × 720), and touch controls must remain usable on mobile.
- Performance matters: `trackPerf` lowers quality automatically on slow devices. New per-frame effects should respect the current `quality` level.

## Git

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-5ebpyg`). Do not push to other branches without permission.
- Do not open a pull request unless the user explicitly asks for one.
