# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** — a Raiden-style vertical shoot-'em-up that runs in the browser. The entire game is a single self-contained file, `index.html`, with inline CSS and JavaScript and no external dependencies. `README.md` is a placeholder.

## Repository layout

```
index.html   # The whole game: markup (~lines 1–421), CSS (lines 10–359), JS (lines 422–1667)
README.md    # Placeholder; contains only the project title
CLAUDE.md    # This file
```

There is no `package.json`, build step, bundler, test suite, linter, or CI configuration. Do not add any of these unless the user asks.

## Running and testing

- **Run:** open `index.html` directly in a modern browser, or serve the directory with any static server (for example `python3 -m http.server`).
- **Test:** there is no automated test suite. Verify changes by playing the game in a browser. Check at least:
  - Desktop controls (keyboard and mouse) and touch controls.
  - All three difficulties.
  - Stage progression through a boss fight.
  - The pause and game-over flows.
  - Mute and reduced-motion toggles.
- **Syntax check after JS edits:** extract the script and parse it, for example `node --check` on the extracted block, or simply load the page and confirm there are no console errors.

## Architecture (inside `index.html`)

The JavaScript is one IIFE (`'use strict'`) containing these parts, roughly in order:

1. **DOM references and storage keys.** `STORAGE_*` constants store `best score`, `mute`, `difficulty`, and `reduced motion` in `localStorage` under the `skyfighter.*` prefix.
2. **Accessibility and UX helpers.** `announce()` writes to a live region, and `trackPerf()` adapts a `quality` level to frame time.
3. **Audio.** A Web Audio synth: `ensureAudio()`, `beep()`, `noiseBurst()`, and a `sfx` object. There are no audio files.
4. **Config tables.** These drive the game balance and should be the first place to look when tuning:
   - `DIFFICULTIES`: spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier.
   - `KILLS_PER_STAGE` (18): kills needed before a boss spawns.
   - `THEMES`: six sky palettes cycled by stage.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaves), and `tank` (4 HP, appears from stage 2).
   - `BOSSES`: six boss designs cycled by `(stage - 1) % 6`, with an HP multiplier each.
   - `BOSS_PATTERNS`: bullet patterns per boss (radial, aimed spread, columns, spiral, cross, homing, double ring).
5. **Input.** Keyboard (`keydown`/`keyup` on `e.code`), mouse on the canvas, a virtual joystick and FIRE/BOMB buttons for touch, and optional device motion (`motionBtn`).
6. **Game state.** Module-level `let` variables (`player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, `boss`, `score`, `lives`, `stage`, and so on). `resetGame()` initializes them.
7. **Simulation.** `update(dt)` is the per-frame step. It handles movement, firing, spawning, collisions, power-up pickup, and boss logic. `updateBoss(dt)` runs boss behavior. `killBoss()` advances the stage. `loseLife()` and `endGame()` handle damage and game over.
8. **Rendering.** `draw()` and helpers such as `drawPlane`, `drawBossShip`, and `drawClouds`. Rendering reads state but must not mutate it.
9. **Main loop.** `loop(now)` runs on `requestAnimationFrame`, computes `dt`, and calls `update` and `draw`.

### Game rules worth knowing

- **Weapons:** `vulcan` (a spread of bullets) and `laser` (piercing beams). Weapon power-ups raise the level up to 3, then toggle the weapon and reset the level to 1.
- **Power-ups:** `life` (up to `maxLives`), `bomb` (up to `maxBombs`), and `weapon`. Each has a distinct color in `draw()`.
- **Bombs:** `useBomb()` is triggered by X, Shift, or the BOMB button.
- **Pause:** P or Escape, or the pause button.
- **Score:** `addScore()` applies a combo multiplier that `breakChain()` resets. Best score persists in `localStorage`.

## Conventions

- Keep the game in one file unless the user asks for a restructure. Splitting it is a significant change and should be proposed first.
- Keep the existing style: `const`/`let`, arrow functions for callbacks, `camelCase` identifiers, and `UPPER_SNAKE_CASE` for config constants.
- Put tuning values in the config tables above rather than hard-coding them in logic.
- Preserve the `localStorage` keys. Changing them would reset players' saved best score and settings.
- The existing `localStorage` reads and writes are not wrapped in try/catch. New storage access should be, because it can throw in restricted contexts such as some private-browsing modes.
- Keep the layout working on phones. The viewport meta disables zoom, and the canvas scales to fit the container.
- Keep the reduced-motion option working. `reducedMotion` currently gates screen shake (`screenShake()`) and the hit and bomb flashes (`flashHit()`, `flashBomb()`). New visual effects that flash or shake should respect it too.

## Git

- Develop on the branch `claude/gifted-tesla-67h1us`. Do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
