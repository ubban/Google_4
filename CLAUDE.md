# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free front-end project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single HTML5 canvas page.

| File        | Purpose                                                                 |
|-------------|-------------------------------------------------------------------------|
| `index.html`| The entire game: inline `<style>`, the DOM/HUD markup, and one inline `<script>` IIFE. |
| `README.md` | Minimal placeholder (title plus a timestamp line).                      |
| `CLAUDE.md` | This file.                                                              |

There is no build step, no package manager, no bundler, no test suite, and no linter configuration. Do not add one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests. Verify gameplay changes by playing in a browser: start, fire, bomb, pause, lose a life, reach a boss, and check the game-over overlay.
- Check both desktop (keyboard and mouse) and touch layouts when touching input or HUD code. Touch controls are only shown when `ontouchstart` or `maxTouchPoints` is detected.

## Code layout inside `index.html`

The script is a single `(function () { 'use strict'; ... })();` IIFE. Keep new code inside it so no globals leak.

Rough order of sections in the script:

1. **DOM references**: `const xxxEl = document.getElementById(...)`. Element IDs are referenced from JS, so renaming an ID means updating both the markup and the script.
2. **Storage keys**: `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`, all under the `skyfighter.*` prefix.
3. **Adaptive performance**: `trackPerf` moves a `quality` level (0 full, 1 medium, 2 low) based on a rolling average of frame times.
4. **Tuning tables**:
   - `DIFFICULTIES` (`easy`, `normal`, `hard`): spawn rates, enemy speed, enemy shoot chance, starting lives and bombs, and a boss HP multiplier.
   - `KILLS_PER_STAGE` (18): kills needed before a boss appears.
   - `THEMES`: six sky palettes that cycle by stage.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP, appears from stage 2).
   - `BOSSES`: six bosses, each with its own colors and an `hpMul`. Their attack patterns are in `BOSS_PATTERNS`.
5. **Audio**: a small WebAudio synth (`beep`, `noiseBurst`, and an `sfx` object). Audio is created lazily by `ensureAudio()`, which browsers require after a user gesture.
6. **HUD helpers**: `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`, `announce` (writes to the `aria-live` region).
7. **Input**: keyboard (`keys[e.code]`), touch joystick and buttons, and mouse steering or fire on the canvas. Keyboard and joystick input take priority when active.
8. **Game logic**: `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `useBomb`, `fireWeapon`, `loseLife`, `endGame`, `togglePause`.
9. **Rendering**: `draw()` plus `drawPlane`, `drawBossShip`, `drawClouds`. Everything is drawn to a fixed `480 x 720` canvas (`BASE_W` and `BASE_H`) and CSS-scaled to fit the window.
10. **Main loop**: `loop(now)` clamps `dt` to 50 ms, then calls `update` and `draw` while the game is running and not paused.

## Game rules worth knowing before changing things

- **Scoring**: a kill adds `base * multiplier`. The chain counter increases with each kill. The multiplier is `1 + min(9, floor(chain / 5))`. The chain breaks after 2.2 s without a kill.
- **Stages**: after `KILLS_PER_STAGE` kills, a boss spawns about 1.2 s later. Defeating the boss increments `stage`, which changes the theme and difficulty curve.
- **Weapons**: two weapon types, `vulcan` and `laser`, with three power levels. A weapon power-up raises the level, and at level 3 it switches weapon type and resets the level to 1.
- **Power-ups**: `life` (about 6% of drops), `bomb` (about 8%), and `weapon` (about 20%). Drops are rolled in `maybeSpawnPowerUp`.
- **Bombs** clear all enemy bullets and regular enemies (each cleared enemy awards 5 points), and deal 24 damage to the boss. Bombs can be triggered with `X`, Shift, or the touch BOMB button. Bombs start full at the difficulty's bomb count (3 on easy, 2 on normal and hard), and bomb power-ups refill up to that same cap.
- **Best score** is saved to `localStorage` when a run ends. It is not saved on every kill.
- **Reduced motion** turns off screen shake, flash, and the low-health pulse. It defaults to the `prefers-reduced-motion` media query and is stored once the user toggles it.

## Controls (keep the in-game hint in sync)

The hint text is in `#controlsHint` in the markup. If you change a binding, update that text too.

- Keyboard: Arrows or WASD to move, Space to fire, `X` or Shift for a bomb, `P` or Esc to pause.
- Mouse: move to steer, click to fire.
- Touch: drag on the left side to fly, tap FIRE, tap BOMB.

## Conventions

- Keep everything in the single `index.html` file unless the user asks for a split. Do not introduce frameworks, build tools, or CDN dependencies without being asked.
- Preserve the existing style: 2-space indentation, single quotes in JS, `const` by default, and short comment banners like `// ---------- Input ----------`.
- Keep the game loop allocation-light. Avoid creating new arrays or closures per frame in `update` or `draw`.
- Any new persisted setting should use a `skyfighter.*` key and be read with a fallback default, the way the existing ones are.
- Keep accessibility hooks working: announce important state changes through `announce()`, and respect the reduced-motion flag for any new visual shake or flash effect.
- Keep the layout responsive. The canvas is scaled with `Math.min(window / BASE, 1.6)`, so new HUD elements should work from small phone screens up to desktop.

## Git and commits

- Develop on the branch assigned to the session. Do not push to other branches without explicit permission.
- Write concise commit messages in the imperative mood. Describe what changed and why.
- Do not open pull requests unless the user asks for one.
