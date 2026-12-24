# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a single-page HTML5 canvas game, **Sky Fighter**: a Raiden-style vertical shoot-em-up.

- The entire game lives in one file: `index.html` (~1,670 lines). CSS is in an inline `<style>` block (lines 10–359), markup in the body (lines 360 onward), and all JavaScript in one inline `<script>` IIFE at the end of the file.
- `README.md` is a placeholder with no project documentation.
- There is no build step, package manager, bundler, test suite, or linter. Do not introduce one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser, and check each affected path: keyboard, mouse, touch, pause, bombs, boss fights, game over, and the difficulty selector.
- Keep the game working at the base resolution (`BASE_W = 480`, `BASE_H = 720`) and on narrow mobile viewports, since `resize()` scales the canvas.

## Code architecture (inside the `<script>` IIFE)

Work is organized in commented sections. Keep that structure when adding code:

1. **DOM references and constants**: element lookups, `STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`.
2. **Adaptive performance**: `trackPerf()` moves a `quality` level (0 full, 1 medium, 2 low) based on the rolling average frame time.
3. **Audio**: `ensureAudio()`, `beep()`, `noiseBurst()`, and the `sfx` helpers. All sound is synthesized with the Web Audio API; there are no audio files. Respect `muted`.
4. **HUD and feedback**: hearts, bombs, combo pops, stage banner, screen shake, hit and bomb flashes, `announce()` for screen-reader live text.
5. **Input**: keyboard (`keys` map), mouse (`canvasPointFromEvent`), touch joystick and buttons.
6. **Game state**: `resetGame()`, `update(dt)`, spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), weapons (`fireWeapon`), bombs (`useBomb`), scoring and the kill chain (`addScore`, `breakChain`).
7. **Bosses**: `BOSS_PATTERNS` (bullet patterns such as radial, spiral, cross, homing, and double ring), `updateBoss()`, `killBoss()`.
8. **Rendering**: `draw()`, `drawPlane()`, `drawBossShip()`, `drawClouds()`, with parallax layers and a sun glow.
9. **Main loop**: `loop(now)` clamps `dt` to 0.05 s, then calls `update` and `draw` only while running and not paused. It is started with `requestAnimationFrame`.

Game-logic code and rendering code are separate. Keep update logic out of `draw*` functions.

## Conventions

- Plain ES2015+ JavaScript, `'use strict'`, and no dependencies. Do not add external libraries or CDN links without asking.
- Use `const` by default and `let` only when reassigned. Constants are `UPPER_SNAKE_CASE`, and the file's style is 2-space indentation with single quotes.
- Scale gameplay values with `dt` (seconds), not frame counts, so the game runs the same at different frame rates.
- Add tunable numbers to the existing config objects (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) instead of hard-coding them in logic.
- Respect the existing performance and motion switches: `quality` already scales particle counts and turns off shadow glow at lower levels, and `reducedMotion` suppresses screen shake and flashes. New effects should honor both.
- Accessibility: keep the `prefers-reduced-motion` handling and the `aria`/`srLive` announcements working when you change related UI.

## Persistence

`localStorage` keys, all prefixed `skyfighter.`:

| Key | Contents |
| --- | --- |
| `skyfighter.bestScore` | Best score, as a number string |
| `skyfighter.muted` | `'1'` when muted |
| `skyfighter.difficulty` | `easy`, `normal`, or `hard` |
| `skyfighter.reducedMotion` | `'1'` or `'0'`; if absent, the OS preference is used |

Changing these keys or their formats breaks existing players' saved data. Migrate them deliberately if you must change them.

## Controls (keep the in-game hint in sync)

The hint text is `#controlsHint` in the overlay. If you change controls, update it.

- Mouse: move to steer, click to fire.
- Arrows or WASD: move. Space: fire. X or Shift: bomb. P or Esc: pause.
- Touch: drag the left zone to fly, tap FIRE, tap BOMB.

## Game design facts

- Difficulty settings: `easy`, `normal` (default), and `hard`. They set spawn rate, enemy shoot chance, lives, starting bombs, and boss HP multiplier.
- Stages advance after `KILLS_PER_STAGE` (18) kills and end with a boss. Stage themes cycle through `THEMES`, and bosses cycle through `BOSSES`.
- Enemy types: `grunt`, `interceptor` (weaving), and `tank` (4 HP, from stage 2).
- Weapons have 3 power levels (Vulcan and Laser). Power-ups include weapon level, bomb, and extra life.
- Smart bombs clear the screen and damage bosses.

## Git and workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-leog55`). Do not push to `main` without explicit permission.
- Keep commits focused. Commit messages should describe the gameplay or code change, using the existing style of the history (for example, "Add Sky Fighter: ...").
- Before changing `index.html`, read the relevant section first. The file is large, and most changes touch only one section.
- Keep this file accurate. Update it when the architecture, controls, storage keys, or conventions change.
