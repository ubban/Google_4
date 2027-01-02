# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free web project. Its only substantive content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up rendered on an HTML5 `<canvas>`.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`, ~lines 10–359), and JavaScript (`<script>`, ~lines 422–1667). |
| `README.md` | Placeholder; the project title only. |
| `CLAUDE.md` | This file. |

There is no build step, package manager, test suite, or linter. Everything is plain HTML, CSS, and vanilla JS (ES2015+, `'use strict'`) inside one IIFE.

## Running locally

Open `index.html` directly in a browser, or serve the directory statically:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Architecture of `index.html`

The script is wrapped in a single `(function () { ... })();` IIFE. Nothing is exposed on `window`.

**Sections, roughly in source order:**

1. **DOM references**: `const` handles to every element by id (`gameCanvas`, `overlay`, `hud` stats, `touchControls`, `bossBarWrap`, etc.). If you add a UI element, fetch it here.
2. **Persistence keys**: `localStorage` keys are namespaced `skyfighter.*`:
   - `skyfighter.bestScore`
   - `skyfighter.muted`
   - `skyfighter.difficulty`
   - `skyfighter.reducedMotion`
3. **Adaptive performance**: `trackPerf(dt)` samples the last 45 frame times and steps a `quality` level (0 full, 1 medium, 2 low) to keep frame rate up.
4. **Tuning tables** (edit these for balance changes):
   - `DIFFICULTIES`: spawn timing, enemy speed, shot chance, starting lives and bombs, boss HP multiplier.
   - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
   - `THEMES`: per-stage sky gradient, cloud, and sun colors. Cycled by stage.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP, unlocks at stage 2). Each has size, HP, speed multiplier, colors, score value, and `minStage`.
   - `BOSSES`: six bosses (VANGUARD → TITAN), each with colors and `hpMul`.
   - `BOSS_PATTERNS`: bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring) used by `updateBoss`.
5. **Audio**: Web Audio API, created lazily by `ensureAudio()`. `beep()` and `noiseBurst()` are the two primitives; `EXPLODE_SFX` maps enemy types to sound effects. Sound is muted via the top-bar button and persisted.
6. **UI helpers**: `renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`, `flashHit`, `flashBomb`, and `announce()` (writes to the `aria-live` region for screen readers).
7. **Input**:
   - Keyboard (`keydown`/`keyup` into a `keys` map): arrows/WASD to move, Space to fire, X or Shift for bomb, P or Esc to pause.
   - Mouse: move to steer, click to fire (`canvasPointFromEvent`).
   - Touch: a virtual joystick in `moveZone`, plus FIRE and BOMB buttons.
8. **Sizing**: the canvas uses a logical `BASE_W × BASE_H` (480 × 720) and `resize()` scales it to fit the window.
9. **Game state**: `resetGame()` initializes all state. `update(dt)` advances the simulation; `draw()` renders it. Both take `dt` in seconds, clamped to 0.05 s in `loop()`.
10. **Weapons and power-ups**: `fireWeapon()` implements Vulcan/Laser with three levels. `applyPowerUp()` handles weapon upgrades, bombs, and extra lives. `useBomb()` clears the screen and damages bosses.
11. **Bosses**: `spawnBoss()` starts a boss after a stage's kill quota. `updateBoss()` cycles patterns; `killBoss()` advances the stage.
12. **Lifecycle**: `loseLife()`, `endGame()` (updates best score and shows the overlay), and `togglePause()`.
13. **Main loop**: `loop(now)` runs on `requestAnimationFrame`. It computes `dt`, calls `update` and `draw` while running and not paused, and applies screen shake.

**Game flow:** overlay → `startBtn` → `resetGame()` → loop. Reaching `KILLS_PER_STAGE` kills spawns the stage's boss (after a 1.2 s delay). The stage only advances in `killBoss()`, which increments `stage`, resets `stageKills`, and shows the stage banner. The theme cycles as `THEMES[(stage - 1) % THEMES.length]`. Losing the last life calls `endGame()`, which shows the overlay with stats.

## Conventions

- **Single file.** Keep the game in `index.html` unless the user asks to split it. Do not introduce a bundler, framework, or npm dependency without explicit approval.
- **No external network requests.** The game must run offline from a static server. Do not add CDN scripts or fonts without asking.
- **Vanilla JS, no globals.** New code goes inside the existing IIFE. Use `const`/`let`; keep `'use strict'` intact.
- **Tune via the tables.** Prefer changing the constants in `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, and `THEMES` over hard-coding numbers in logic.
- **Frame-rate independence.** Movement and timers use `dt` (seconds). Do not use per-frame increments without scaling by `dt`.
- **Accessibility.** Respect `reducedMotion` (disables screen shake, flash, and vignette pulse). New feedback effects should have a reduced-motion path. Announce important state changes with `announce()`.
- **Persistence.** Wrap new `localStorage` keys in the `skyfighter.` namespace and declare them alongside the existing `STORAGE_*` constants.
- **Touch parity.** Any new player action needs a keyboard binding, and a touch control if it is a core action.

## Verification

There are no automated tests. For changes to game logic or rendering:

1. Serve the directory and load the game in a browser.
2. Check the console for errors during a full run: start, play, lose a life, use a bomb, clear a stage, reach a boss, and game over.
3. Test at least one non-default difficulty if you changed tuning.
4. For visual changes, compare at both desktop and narrow (mobile) viewport sizes.

Be explicit in your summary about which of these you actually ran.

## Git

- Development branch for Claude sessions: `claude/gifted-tesla-bhbmzv`. Do not push to other branches without permission.
- Commit messages: imperative summary line, followed by a body explaining the *why* when it is not obvious.
- Do not open pull requests unless the user asks for one.
