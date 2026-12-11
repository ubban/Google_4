# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs entirely in the browser. It is a single self-contained file, `index.html`, which holds the HTML, CSS, and JavaScript. `README.md` contains only a title and should not be relied on for documentation.

There is no build step, no package manager, no bundler, no framework, and no external dependencies or CDN calls. Keep it that way unless the user explicitly asks for a change in tooling.

## Repository layout

```
index.html   # The entire game: markup (lines ~361-421), CSS (~10-359), JS (~422-1667)
README.md    # Title only
CLAUDE.md    # This file
```

Inside `index.html`, the JavaScript is one IIFE (`(function () { 'use strict'; ... })();`). Nothing is exported to `window`, so all game state is local to that closure.

## Running and verifying

- There is no build, lint, or test command. Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- Verify gameplay changes by actually playing them in a browser. Syntax-only checks are not enough. Check the Start screen, a full stage, a boss fight, a life lost, a game over, and pause/resume.
- For touch and layout changes, test at phone width (the viewport meta disables user scaling, and `touch-action: none` is set on the body and canvas).

## Architecture notes

- **Rendering:** a single `<canvas id="gameCanvas">` drawn with the 2D context. The logical play area is `BASE_W = 480` by `BASE_H = 720`, scaled to fit via `resize()`.
- **Main loop:** `loop(now)` calls `update(dt)` and `draw()` each frame. Keep per-frame work in `update`/`draw`, not in event handlers.
- **Adaptive quality:** `trackPerf(dt)` watches a rolling average of 45 frame times and steps `quality` between full, medium, and low. Visual effects should respect this value.
- **Difficulty:** `DIFFICULTIES` (`easy`, `normal`, `hard`) controls spawn rate, enemy speed, enemy fire chance, starting lives, starting bombs, and boss HP multiplier. Add tuning there, not as magic numbers in the logic.
- **Stages:** `KILLS_PER_STAGE` (18) kills advance the stage. `THEMES` cycles sky palettes by stage. `ENEMY_TYPES` gates enemies by `minStage`.
- **Bosses:** `BOSSES` defines the boss roster and `BOSS_PATTERNS` defines their attack patterns (radial, spread, columns, spiral, cross, homing, double ring). `updateBoss`, `killBoss`, and `spawnBoss` manage the fight.
- **Weapons and power-ups:** `fireWeapon()` handles the Vulcan and Laser weapons with 3 power levels. `applyPowerUp()` handles weapon level, bomb, and extra life. `useBomb()` clears the screen and damages bosses.
- **Score:** `addScore()` applies a kill-chain multiplier. `breakChain()` resets it.
- **Audio:** Web Audio, created lazily by `ensureAudio()` after a user gesture. Sound helpers are `beep()` and `noiseBurst()`. Respect the mute toggle.
- **Accessibility:** `announce()` writes to the `#srLive` aria-live region. Reduced motion (screen shake, flash, vignette pulse) is controlled by the motion toggle and `prefers-reduced-motion`.

## Persistence

The game stores four keys in `localStorage`. Keep the names stable, since changing them would reset players' saved data:

| Key | Meaning |
| --- | --- |
| `skyfighter.bestScore` | Best score (number) |
| `skyfighter.muted` | `'1'` when muted |
| `skyfighter.difficulty` | `'easy'`, `'normal'`, or `'hard'` |
| `skyfighter.reducedMotion` | `'1'` or `'0'`; absent means follow the OS preference |

Wrap any new storage access in try/catch. Private browsing and blocked storage can throw.

## Input

- **Keyboard:** arrows or WASD to move, Space to fire, X or Shift to bomb, P or Escape to pause. Space's default is prevented so the page does not scroll.
- **Mouse:** move to steer, hold the mouse button to fire (`mousedown` sets `firing`, `mouseup` on window clears it).
- **Touch:** a floating joystick in the left zone (`moveZone`), with FIRE and BOMB buttons on the right. `touchControls` is the container.

If you add a control, update the `#controlsHint` text in the overlay so it stays accurate.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split it. If you split it, update this file.
- Plain ES2015+ JavaScript, no transpilation. Match the existing style: 2-space indent, single quotes, `const`/`let`, arrow functions for callbacks, and `function` declarations for named helpers.
- Name new tuning constants in the existing config blocks (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) instead of hard-coding values in the logic.
- Keep CSS inline in the `<style>` block. The file currently uses no CSS custom properties, so use literal colors, matching the existing palette, and `clamp()`-based sizing for the HUD.
- Do not add analytics, network requests, or external scripts or fonts.
- Use the `sr-only` / `srLive` pattern for any new text that screen-reader users should hear.

## Git workflow

- Develop on the branch named by the session (currently `claude/gifted-tesla-dnk5ov`). Do not push to other branches without permission.
- Commit only when asked, or as part of a task that requires committing.
- Do not open a pull request unless the user asks for one.

## Known gaps

- No automated tests, linting, or formatting tooling exists yet.
- `README.md` has no setup or usage instructions.
