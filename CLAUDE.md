# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small, dependency-free web project containing one game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up rendered on an HTML5 `<canvas>`.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`, roughly lines 10–421) and JavaScript (`<script>`, roughly lines 422–1668). |
| `README.md` | Placeholder. Contains only the repo name and a timestamp. |

There is no build step, no package manager, no test suite, and no linter configured. Do not add them unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the folder with any static server (for example `python3 -m http.server`).
- There are no automated tests. Verify changes by loading the page and playing: start a game, check firing, bombs, pause (`P`/`Esc`), difficulty buttons, mute, reduced-motion toggle, and a boss fight (a stage boss spawns once `stageKills` reaches `KILLS_PER_STAGE`).
- For UI or gameplay changes, a headless Playwright run (Chromium is preinstalled in the cloud environment) is a reasonable check. Capture a screenshot when the change is visual.

## Code layout inside `index.html`

The script is one IIFE with `'use strict'`. Everything lives inside it, so nothing is exposed on `window`.

Major sections, in order of appearance:

1. **DOM references**: `const xxxEl = document.getElementById(...)`. Every element id used by the script is declared at the top. If you rename or add a DOM id, update both the markup and this block.
2. **Storage keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Changing a key silently resets that player setting, so treat renames as a behavior change.
3. **Adaptive performance**: `trackPerf` drops a `quality` level (0 full, 1 medium, 2 low) when the average frame time is too slow, and raises it again when frames are fast.
4. **Tuning tables**:
   - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rate, enemy speed, shoot chance, starting lives and bombs, boss HP multiplier.
   - `KILLS_PER_STAGE` (18): kills needed to trigger a boss.
   - `THEMES`: six sky palettes, selected by `(stage - 1) % THEMES.length`.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP). `minStage` gates spawns.
   - `BOSSES`: six bosses, each with colors and an `hpMul`.
   - `BOSS_PATTERNS`: one array of bullet-pattern functions per boss, using helpers such as `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`.
5. **Audio**: a lazily created `AudioContext` (`ensureAudio`) and an `sfx` object built from `beep` and `noiseBurst`. Audio starts only after a user gesture.
6. **Rendering helpers**: `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`.
7. **Canvas and input**: the canvas is a fixed 480×720 logical size (`BASE_W`, `BASE_H`) scaled to fit the window. Input is keyboard (`keys` map on `e.code`), mouse (move and fire on the canvas), and touch (`joystick*` and `fireBtn`/`bombBtn`, shown only on touch devices).
8. **Game state and logic**: `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `fireWeapon`, `useBomb`, `addScore`/`breakChain` (kill-chain multiplier), `loseLife`, `killBoss`, `endGame`, `togglePause`.
9. **Drawing**: `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()`.
10. **Main loop**: `loop(now)` clamps `dt` to 0.05 s, updates and draws only while running and not paused, and is started with `requestAnimationFrame`. The start button is wired at the bottom.

### Power-ups

Dropped by destroyed enemies (`maybeSpawnPowerUp`):

- `life`: +1 life, up to the difficulty maximum.
- `bomb`: +1 bomb, up to the difficulty maximum.
- `weapon`: raises weapon level 1→3. Past level 3 it switches between `vulcan` and `laser` and resets to level 1.

## Conventions

- **Single file.** Keep the game in `index.html` unless the user asks for a split. Do not introduce a bundler, framework, or npm dependencies.
- **Plain JavaScript, ES2017+ features only** that already appear in the file (arrow functions, `const`/`let`, template literals, `Array` methods). Match the existing 2-space indentation and single quotes.
- **Tuning values are inline numbers in tables.** Change balance by editing the tables at the top of the script, not by scattering new magic numbers through `update`/`draw`.
- **Keep the game loop allocation-light.** Bullets and enemies are pushed and spliced from arrays each frame. Avoid creating new closures or large objects inside `update`/`draw` when a plain array or number will do.
- **Accessibility is part of the feature set.** Preserve the `srLive` announcements, the reduced-motion toggle (which suppresses screen shake, flash, and pulse), and the keyboard controls.
- **Respect the mute and pause flows.** Any new sound must go through `sfx` and check `muted`. Any new time-based behavior must stop while `paused` is true.

## Git

- Development branch for Claude Code sessions: `claude/gifted-tesla-xunjik`. Commit and push there. Do not push to `main` without explicit permission.
- Commit messages should describe the gameplay or code change in the imperative mood, with a short body when the change is non-trivial.
- Do not open a pull request unless the user asks for one.

## Known gaps (for context, not requests)

- `README.md` is a placeholder; it does not describe the game or how to run it.
- There are no tests, linting, or CI. Verification is manual or via ad hoc Playwright scripts.
