# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Sky Fighter is a Raiden-style vertical shoot-'em-up that runs in the browser on an HTML5 `<canvas>`. It is a single self-contained file:

- `index.html` — all markup, CSS, and JavaScript for the game.
- `README.md` — minimal project readme.

There is no build step, no package manager, no bundler, and no test suite. Do not introduce any of these unless the user asks for them.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static file server. No install is needed.

## Structure of `index.html`

The file is organized in three blocks, in this order:

1. **`<style>` (roughly lines 10–359)** — dark-theme styling. Layout is centered in `#container`; the HUD (`#hud`), boss bar (`#bossBarWrap`), combo/stage popups, screen-edge vignette and flash overlays, touch controls, and the start/pause overlay (`#overlay`) are all absolutely positioned on top of the canvas.
2. **`<body>` markup (roughly lines 361–421)** — `#gameCanvas`, HUD elements (score, best, multiplier, weapon level, hearts, bombs), touch controls (`#touchControls`, `#joystickBase`, `#bombBtn`, `#fireBtn`), top-bar buttons (mute, reduced motion, pause), the screen-reader live region (`#srLive`), and the start overlay with difficulty selection.
3. **`<script>` (roughly lines 422–1667)** — all game logic, in one scope. Major sections, in source order:
   - **Storage keys and announce** — `STORAGE_*` constants in `localStorage` (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`) and `announce()` for screen readers.
   - **Adaptive performance** — `trackPerf()` monitors frame time.
   - **Config tables** — `DIFFICULTIES`, `KILLS_PER_STAGE` (18), `THEMES`, `ENEMY_TYPES`, `BOSSES`.
   - **Audio** — a WebAudio synthesizer (`ensureAudio`, `beep`, `noiseBurst`). Sound is generated in code; the game ships no audio assets.
   - **HUD and feedback helpers** — `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`.
   - **Canvas sizing** — `BASE_W = 480`, `BASE_H = 720`; `resize()` scales the logical playfield to the viewport.
   - **Input** — keyboard, mouse, and touch (`joystickStart/Move/End`, `canvasPointFromEvent`).
   - **Game state** — `resetGame()`, then `update(dt)` for simulation and `draw()` for rendering, driven by `loop(now)`.
   - **Spawning and combat** — `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, `useBomb`, `addScore`, `breakChain`, `applyPowerUp`.
   - **Boss patterns** — `BOSS_PATTERNS` plus the `fire*` helpers (radial, aimed spread, columns, spiral, cross, homing, double ring). `updateBoss`, `killBoss`.
   - **Life and game flow** — `loseLife`, `endGame`, `togglePause`.
   - **Rendering** — `drawPlane`, `drawBossShip`, `drawClouds`, `draw()`.

Keep new code in the matching section. If a new section is needed, add it in the same `// ---------- Name ----------` comment style the file already uses.

## Conventions

- **Single file.** Keep HTML, CSS, and JS in `index.html`. Do not split out modules or add external scripts, fonts, or images unless the user asks. The game's audio and graphics are generated in code.
- **No dependencies.** Use only browser built-ins (Canvas 2D, WebAudio, `localStorage`, pointer and keyboard events).
- **Logical coordinates.** Game logic works in the fixed `BASE_W × BASE_H` (480 × 720) space. Do not hard-code screen pixel sizes in game logic.
- **Time-based updates.** `update(dt)` takes a delta-time argument. New movement or timers should use `dt`, not frame counts.
- **Accessibility.** Respect the reduced-motion toggle (`skyfighter.reducedMotion`) for screen shake, flashes, and pulses. Announce important state changes through `announce()` so they reach `#srLive`.
- **Persisted settings.** Use the existing `STORAGE_*` keys for any saved state, and wrap `localStorage` access so the game still runs when storage is unavailable.
- **Controls stay in sync.** Keyboard, mouse, and touch controls must all work. If you change a control, update the `#controlsHint` text as well.

## Verifying changes

There are no automated tests. To verify a change:

1. Open `index.html` in a browser (or use a headless browser for automated checks).
2. Start a game, and check the affected behavior: movement, firing, bombs, power-ups, boss patterns, stage transitions, pause, and game over.
3. Check both desktop (keyboard/mouse) and touch layouts when UI or input code changes.
4. Confirm there are no errors in the browser console.

Report what was and was not tested. If you could only verify by reading the code, say so.

## Git workflow

- Develop on the branch assigned to the session (currently `claude/gifted-tesla-f5hz6a`). Do not push to other branches without explicit permission.
- Do not create pull requests unless the user explicitly asks.
- Keep commits focused, and write messages that describe the gameplay or code change.
