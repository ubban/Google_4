# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a single-file, browser-based vertical shoot-em-up (Raiden-style). There is no build step, no package manager, and no test suite.

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–359), and JavaScript (`<script>`, ~lines 422–1667). All game logic lives inside one IIFE.
- `README.md` — minimal placeholder; no setup instructions.

Git: the default development branch for this work is `claude/gifted-tesla-511i7n`.

## Running the game

No build required. Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`) and visit it. Then click the start button in the overlay.

There are no tests or linters configured. Verify changes by loading the page in a browser and playing. For automated checks, a headless Chromium with Playwright is available in the cloud environment; use `--no-sandbox` if launching via Puppeteer/Lighthouse-style tooling.

## Code layout (inside `index.html`)

Sections of the script, in order:

1. **DOM references** — `getElementById` lookups for HUD, overlay, touch controls, and buttons.
2. **Storage keys** — `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` (all `localStorage`).
3. **Adaptive performance** — `trackPerf` samples the last 45 frame times and steps a `quality` level (0 full / 1 medium / 2 low).
4. **Config tables** — `DIFFICULTIES` (easy / normal / hard: spawn timing, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six sky palettes that cycle per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled).
5. **Audio** — lazily created via `ensureAudio()`; sound effects via `beep` and `noiseBurst`; `muted` is persisted.
6. **HUD / FX helpers** — hearts and bombs rendering, hit/bomb flashes, combo pop, stage banner, screen shake.
7. **Input** — keyboard (`keys` map by `e.code`), on-screen joystick + fire/bomb buttons for touch, mouse-follow on the canvas.
8. **Game state** — `resetGame()` initializes `player`, arrays (`bullets`, `enemyBullets`, `powerUps`, enemies), score, chain/multiplier, stage, and boss state.
9. **Spawning & combat** — `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, `useBomb`, `addScore`/`breakChain`.
10. **Update** — `update(dt)` moves the player, fires, advances bullets/enemies/power-ups, checks collisions, and triggers stage progression.
11. **Power-ups** — `applyPowerUp` handles `life`, `bomb`, and `weapon` (toggles `vulcan` ↔ `laser`).
12. **Boss patterns** — `BOSS_PATTERNS` array of bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring); `updateBoss`, `killBoss`.
13. **Lifecycle** — `loseLife`, `endGame` (writes best score), `togglePause`.
14. **Render** — `draw()` renders the background (themed sky, clouds, sun), then entities and FX on the `gameCanvas` 2D context. `drawPlane` and `drawBossShip` are the sprite routines.
15. **Main loop** — `loop(now)` clamps `dt` to 50 ms, calls `trackPerf`, then `update` + `draw` when running and not paused. Started with `requestAnimationFrame`.

The canvas is a fixed logical size (`BASE_W` 480 × `BASE_H` 720) scaled by `resize()`.

## Controls

| Action          | Keyboard                         | Touch / mouse                 |
|-----------------|----------------------------------|-------------------------------|
| Move            | Arrow keys or WASD               | Joystick (left) / mouse-follow on canvas |
| Fire            | Space (hold)                     | Fire button (hold)            |
| Bomb            | X or Shift                       | Bomb button                   |
| Pause           | P or Escape                      | Pause button                  |

Difficulty, mute, and reduced-motion are toggled from the overlay/HUD buttons.

## Conventions

- **Single file.** Keep game code in `index.html` unless the user asks for a split. Don't introduce a bundler, framework, or npm dependencies without asking.
- **No global leaks.** New code belongs inside the existing IIFE; don't add top-level globals.
- **Tuning lives in tables.** Prefer adding or adjusting entries in `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`, and `BOSS_PATTERNS` over hard-coding numbers in logic.
- **Persist settings through the `skyfighter.*` keys** and keep them backward compatible.
- **Respect reduced motion.** Effects that shake or flash should check `reducedMotion` (and the `quality` level where relevant).
- **Accessibility.** Status messages go through `announce()` to the `srLive` live region.
- **Time-based updates.** Movement and timers use `dt` (seconds). Spawn timers are frame-based (`spawnTimer -= dt * 60`); keep that convention when editing.
- **Keep the style consistent** with the surrounding code: 2-space indent, single quotes in JS, `const`/`let`, arrow functions for callbacks.

## Making changes

- Read the relevant section before editing; the file is ~1,670 lines and sections are clearly delimited by `// ----------` comments.
- Keep diffs focused. Don't reformat unrelated code.
- After editing, load the page and play a short session (start, move, fire, bomb, pause, and at least one stage transition or boss if the change touches them) to confirm there are no console errors.
- Commit on the designated development branch and push with `git push -u origin <branch>`. Do not open a pull request unless asked.
