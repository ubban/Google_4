# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small, dependency-free browser game, **Sky Fighter** — a Raiden-style vertical shoot-'em-up. The whole game is a single self-contained file:

- `index.html` — inline CSS (`<style>`), HTML overlay/HUD markup, and one IIFE `<script>` containing all game logic, rendering, audio and input.
- `README.md` — a one-line placeholder.

There is no build step, no package manager, no bundler, no tests, and no linter configured. Do not add any of these unless asked.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`) and visit it. Nothing needs to be installed.

## Code layout (inside `index.html`)

The script is wrapped in `(function () { ... })();` so nothing leaks to `window`. Rough order of sections:

1. **Constants & config** (~line 460–530): storage keys (`skyfighter.*` in `localStorage`), `DIFFICULTIES` (spawn rates, enemy speed/fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (6 sky palettes cycled per stage), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (6 bosses).
2. **Persistence & settings**: best score, mute, difficulty and reduced-motion preference are read from and written to `localStorage`. Reduced motion defaults to the `prefers-reduced-motion` media query.
3. **Audio**: a lazily created `AudioContext` (`ensureAudio()`), with synthesized `beep()` / `noiseBurst()` SFX. Audio must only start after a user gesture.
4. **HUD helpers**: hearts, bombs, hit flash, combo pop, stage banner, screen shake, difficulty and mute buttons.
5. **Layout & input**: fixed logical canvas `BASE_W × BASE_H` = 480 × 720, scaled by `resize()`. Keyboard, touch joystick (`moveZone`), on-screen fire/bomb buttons, and mouse input.
6. **Game state & simulation**: `resetGame()`, `update(dt)` (player movement, firing, enemy and bullet updates, collisions, power-up pickup), `applyPowerUp()`, `spawnEnemy()` / `spawnBoss()`, `maybeSpawnPowerUp()`, `useBomb()`, `addScore()` / combo chain (`breakChain()`), `loseLife()`, `endGame()`, `togglePause()`.
7. **Boss patterns**: `BOSS_PATTERNS` is an array of bullet-pattern functions (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`); `updateBoss()` and `killBoss()` drive them.
8. **Rendering**: `draw()` plus helpers `drawPlane`, `drawBossShip`, `drawClouds`, explosions/particles. Everything is drawn to a 2D canvas every frame.
9. **Main loop**: `loop(now)` uses `requestAnimationFrame`, clamps `dt` to 0.05 s, and only calls `update`/`draw` while running and not paused.

## Game mechanics worth knowing

- **Controls**: move with arrow keys or `A`/`D`/`W`/`S` (WASD); fire with Space (hold); bomb with `X` or Shift; pause with `P` or Escape. Mouse and touch are also supported.
- **Lives & bombs** depend on difficulty (`easy`, `normal`, `hard`); the default is `normal`.
- **Power-ups** (`powerUps` array, types `life`, `bomb`, `weapon`) drop from enemies. The weapon cycles level 1→3 and then switches between `vulcan` and `laser`.
- **Stages**: after `KILLS_PER_STAGE` (18) kills a boss spawns. Defeating it advances `stage`, which selects the next `THEMES` entry as `(stage - 1) % THEMES.length`.
- **Best score** is saved under `skyfighter.bestScore`.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not introduce frameworks, bundlers, or external CDN dependencies.
- Preserve the existing style: 2-space indentation, `const`/`let`, plain functions, semicolons on statements.
- Game tuning lives in the constant tables at the top of the script (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`). Prefer changing those over hard-coding numbers in the update loop.
- Keep `dt`-based movement (frame-rate independent). New timers should count down in seconds, not frames.
- Respect `reducedMotion` for any new screen-shake, flashing or particle-heavy effect.
- Don't change `localStorage` key names; existing players' saved scores and settings depend on them.

## Verifying changes

There is no automated test suite. For changes to game logic or rendering:

1. Open `index.html` in a browser (or serve it locally) and play a few stages on each difficulty.
2. Check the console for errors.
3. Confirm pause (`P`/Escape), game over, best-score persistence, mute and reduced-motion toggles still work.
4. On touch-capable layouts, confirm the joystick and fire/bomb buttons still respond.

## Git

- Development branch for this work: `claude/gifted-tesla-5ytyrj`. Push there with `git push -u origin <branch>`.
- Do not open pull requests unless explicitly asked.
