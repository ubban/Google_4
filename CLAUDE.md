# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** — a Raiden-style vertical shoot-'em-up that runs in the browser.
The whole game is one file, `index.html` (about 1,670 lines): HTML markup, inline CSS in `<style>`, and one inline `<script>` IIFE that holds all game logic and rendering on a `<canvas id="gameCanvas">`.

`README.md` is a placeholder and has no project description. Treat `index.html` as the source of truth.

## Repository layout

```
index.html   # the entire game: markup, CSS, and JS
README.md    # minimal placeholder
CLAUDE.md    # this file
```

There is no build step, package manager, test suite, or linter. Do not add one unless asked.

## Running it

Open `index.html` in a browser. No server or install is required. For a quick local server, use `python3 -m http.server` from the repo root.

## Code map (inside the `<script>` IIFE)

- **Config tables:** `DIFFICULTIES` (easy / normal / hard: spawn rate, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six stage skies, indexed by `(stage - 1) % 6`), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, each with its own palette and HP multiplier).
- **Persistence:** `localStorage` keys prefixed `skyfighter.` — `bestScore`, `muted`, `difficulty`, `reducedMotion`. Changing a key name resets player data, so keep them stable.
- **Audio:** `ensureAudio()` creates the Web Audio context lazily, after a user gesture. `beep()` and `noiseBurst()` make the sound effects. `sfx` holds the named cues.
- **Input:** keyboard (`keys[]`, `keydown`/`keyup`), mouse steering and click-to-fire on the canvas, and touch (`moveZone` joystick, `fireBtn`, `bombBtn`).
- **Game state and loop:** `resetGame()` sets up state. `update(dt)` runs game logic. `draw()` renders. `loop(now)` drives both through `requestAnimationFrame`. `dt` is clamped to 0.05 s.
- **Adaptive quality:** `trackPerf()` steps `quality` (0 full, 1 medium, 2 low) from the average frame time over 45 frames. Rendering uses it to reduce effects.
- **Weapons and power-ups:** `fireWeapon()` handles the VULCAN and LASER weapons, with levels. Power-ups are `life`, `bomb`, and `weapon`, spawned by `maybeSpawnPowerUp()` and applied by `applyPowerUp()`.
- **Bosses:** `spawnBoss()`, `updateBoss()`, and `killBoss()`. Attack patterns are the `BOSS_PATTERNS` array of functions (radial, spread, columns, spiral, cross, homing, double ring).
- **Game flow:** `loseLife()`, `endGame()`, `togglePause()`. `startBtn` starts a run. `P` and `Esc` pause.
- **Accessibility:** `announce()` writes to the `srLive` live region. A reduced-motion toggle disables screen shake, flashes, and pulses. Respect `prefers-reduced-motion` on any new effect.

## Controls (from the in-game hint)

- Mouse: move to steer, click to fire.
- Keyboard: arrows or WASD to move, Space to fire, X or Shift to bomb, P or Esc to pause.
- Touch: drag left to fly, tap FIRE, tap BOMB.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not introduce a framework, bundler, or CDN dependency.
- Keep the code style already in the file: 2-space indent, `const`/`let`, single quotes in JS, and an IIFE with `'use strict'`.
- Game balance lives in the config tables at the top of the script. Prefer changing those values over hard-coding numbers in logic.
- Canvas coordinates use the `BASE_W` × `BASE_H` (480 × 720) logical size, scaled by `resize()`. Keep new entities inside that space.
- New sound effects go through `beep` / `noiseBurst` and respect the `muted` flag.
- New persisted settings get a `skyfighter.`-prefixed key.

## Verifying changes

There are no automated tests. After a change, load `index.html` in a browser and check:

1. The game starts from the overlay, and pause (P/Esc) works.
2. Scoring, lives, bombs, and the game-over screen with best score still behave.
3. Mute, difficulty, and reduced-motion toggles persist across a reload.
4. Touch controls appear on touch-capable devices (`ontouchstart` or `maxTouchPoints`), and the layout still fits.
5. The browser console shows no errors.

For a change to balance or a boss, play at least one full stage.

## Git

- Development branch for automated work: `claude/gifted-tesla-rie777`.
- Do not open pull requests unless the user asks for one.
