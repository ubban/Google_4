# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a single-page HTML5 canvas game, **Sky Fighter**: a Raiden-style vertical shoot-em-up.

The whole game lives in one file, `index.html` (~1,670 lines):

- `<style>` block (lines ~10–362): layout, HUD pills, glassmorphic overlay card, touch controls, vignette/flash effects, reduced-motion styles.
- Markup (lines ~363–421): canvas `#gameCanvas`, HUD elements, overlay, touch controls, mute/motion/pause buttons, and a hidden `aria-live` region `#srLive`.
- One `<script>` block (lines ~422–1668), wrapped in an IIFE with `'use strict'`.

`README.md` is a placeholder and contains no project documentation.

There is no build step, no package manager, no bundler, no test suite, and no dependencies. Open `index.html` in a browser to run the game.

## Running and verifying

- Run: open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by loading the page and playing it, ideally with a headless browser (Playwright/Chromium) and a screenshot at `deviceScaleFactor: 2`.
- Check the browser console for errors after any change.

## Code structure (inside the `<script>`)

Sections appear in this order, marked by `// ---------- … ----------` comments:

1. **DOM references and constants**: cached element lookups, `STORAGE_*` localStorage keys, `BASE_W = 480`, `BASE_H = 720` (logical play-field size).
2. **Adaptive performance** (`trackPerf`): rolling 45-frame average drives a `quality` level (0 full, 1 medium, 2 low).
3. **Tuning tables**:
   - `DIFFICULTIES` (easy / normal / hard): spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier.
   - `KILLS_PER_STAGE = 18`.
   - `THEMES`: six sky palettes, cycled by stage as `(stage - 1) % THEMES.length`.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaves), `tank` (4 HP, stage 2+).
   - `BOSSES`: six bosses (VANGUARD → TITAN), each with an `hpMul`.
4. **Audio**: lazily created via `ensureAudio()` (browsers require a user gesture). Procedural sound through `beep()` and `noiseBurst()`; no audio files.
5. **UI helpers**: hearts/bombs rendering, hit/bomb flashes, combo pop, stage banner, screen shake, mute and motion toggles, difficulty selection.
6. **Layout and input**: `resize()` scales the canvas to the viewport; keyboard (`keys[e.code]`), virtual joystick and fire/bomb buttons for touch, and mouse/touch tracking on the canvas.
7. **Game state**: `resetGame()`, `update(dt)` (the main simulation), `applyPowerUp()`, `useBomb()`, `fireWeapon()`, `addScore()` / `breakChain()` (kill-chain multiplier), `loseLife()`, `endGame()`, `togglePause()`.
8. **Bosses**: `spawnBoss()`, `updateBoss(dt)`, `killBoss()`, and the attack library `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, seeded homing, double ring).
9. **Rendering**: `draw()` with helpers `drawPlane`, `drawBossShip`, `drawClouds` (parallax layers), explosions and particles.
10. **Main loop**: `loop(now)` clamps `dt` to 0.05 s, then calls `update` and `draw` only while `running && !paused`. It is started once with `requestAnimationFrame(loop)` at the bottom of the IIFE.

Everything is private to the IIFE; nothing is exposed on `window`.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | Arrow keys or A/D | Virtual joystick (left zone) |
| Fire | Space (hold) | Fire button (hold) |
| Bomb | X or Shift | Bomb button |
| Pause | P or Esc | Pause button |
| Mute | Mute button | Mute button |

Mouse: moving over the canvas steers the ship; mouse-down on the canvas fires.

## Persistence

`localStorage` keys (all prefixed `skyfighter.`):

- `bestScore`: high score.
- `muted`: `'1'` when muted.
- `difficulty`: `easy` | `normal` | `hard` (default `normal`).
- `reducedMotion`: `'1'` / `'0'`. If unset, it follows `prefers-reduced-motion`.

Changing a key name or its value format will silently reset players' saved settings. Treat these as a public contract.

## Conventions

- **Single file.** Keep the game in `index.html` unless the user asks for a split. Don't add a build step or dependencies without asking.
- **Plain JavaScript, ES2015+.** No frameworks, modules, or transpilation. Keep `'use strict'` and the IIFE wrapper.
- **Time-based updates.** Movement and timers use `dt` (seconds). Don't tie logic to frame count.
- **Logical coordinates.** Game logic uses the `BASE_W × BASE_H` play field; `resize()` handles scaling. Don't hard-code pixel sizes for the canvas.
- **Tuning lives in the tables.** Prefer adjusting `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, and `THEMES` over hard-coding magic numbers in the update loop.
- **Audio and motion are optional.** Respect `reducedMotion` for screen shake and flashes, and `muted` for all sound. Any new sound must go through `beep()`/`noiseBurst()` and respect the mute flag.
- **Accessibility.** Announce important state changes through `announce()` (the `aria-live` region). Keep the touch controls usable on mobile.
- **Match existing style.** 2-space indentation, single quotes, arrow functions for callbacks, `const` by default.

## Git

- Development branch for this work: `claude/gifted-tesla-4t18bb`. Push with `git push -u origin <branch>`.
- Commit messages: imperative subject line; describe the gameplay or UI change in the body.
- Do not create pull requests unless explicitly asked.
