# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The whole game lives in a single file, `index.html`, which contains inline CSS, markup, and a single `<script>` IIFE. There is no build step, no package manager, no bundler, and no test suite.

- `index.html` — the entire game (~1,670 lines).
- `README.md` — a one-line placeholder.

To run it, open `index.html` in a browser (or serve the directory with any static server). Nothing needs to be installed.

## Repository layout

```
.
├── index.html   # Game: <style>, DOM/HUD/overlay markup, and <script> with all logic
├── README.md    # Placeholder readme
└── CLAUDE.md    # This file
```

Keep the game as a single self-contained file unless the user asks for a restructure. Do not add a `package.json`, build tooling, or external CDN dependencies without explicit approval.

## Architecture of `index.html`

The script is wrapped in an IIFE with `'use strict'`. Its major sections, in file order, are:

1. **DOM references** — `getElementById` lookups for the canvas, HUD, overlay, touch controls, and buttons.
2. **Persistence keys** — `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`).
3. **Adaptive performance** — `trackPerf` samples frame time and steps a `quality` level (0 full, 1 medium, 2 low) up or down.
4. **Tuning tables** — `DIFFICULTIES` (spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier), `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six bosses cycled by stage), plus `KILLS_PER_STAGE`.
5. **Audio** — a lazily created `AudioContext` (`ensureAudio`), with `beep` and `noiseBurst` helpers and an `sfx` object. Mute state is persisted.
6. **Input** — keyboard listeners on `window`, a virtual joystick and fire/bomb buttons for touch, and pointer-to-canvas mapping.
7. **Game state and logic** — `resetGame`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, `update(dt)`, `applyPowerUp`, `useBomb`, `breakChain`/`addScore` (score multiplier chain), `loseLife`, `endGame`, and `togglePause`.
8. **Boss patterns** — `BOSS_PATTERNS` is a list of bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring) and `updateBoss` / `killBoss`.
9. **Rendering** — `draw()` and helpers (`drawPlane`, `drawBossShip`, `drawClouds`) drawing to a 2D canvas.
10. **Main loop and startup** — `loop(now)` clamps `dt` to 0.05 s, then runs `update` and `draw` when the game is running and not paused. The loop is started with `requestAnimationFrame`.

### Gameplay facts worth knowing

- Base logical resolution is `BASE_W × BASE_H = 480 × 720`; `resize()` scales the canvas to the viewport.
- Controls: move with arrow keys or WASD; fire with Space (hold); bomb with X or Shift; pause with P or Escape. Touch uses the joystick plus FIRE and BOMB buttons.
- Power-ups: `life`, `bomb`, and `weapon`. Weapon power-ups raise the level from 1 to 3, then toggle between `vulcan` and `laser` and reset to level 1.
- Difficulty (`easy` / `normal` / `hard`) is selected on the overlay and persisted.
- Best score is persisted to `localStorage` only when a game ends with a higher score.

## Conventions

- **Style:** Match the existing code. It uses 2-space indentation, single quotes in JS, `const` by default with `let` where reassignment is needed, and arrow functions for callbacks. Keep the section comment banners (`// ---------- Name ----------`).
- **Naming:** `camelCase` for functions and variables, `UPPER_SNAKE_CASE` for module-level constants and tuning tables, and `STORAGE_*` prefixed constants for `localStorage` keys.
- **No dependencies:** Use only the Canvas 2D API, Web Audio, and DOM APIs already in use.
- **Tuning changes:** Prefer editing the data tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) over hard-coding numbers in logic.
- **Accessibility:** Preserve the reduced-motion toggle (screen shake, flash, and pulse effects respect `reducedMotion`), the `aria-live` announcer (`announce()`), and the `sr-only` status region when adding UI.
- **Performance:** The `update` and `draw` paths run every frame. Avoid per-frame allocations where practical, and respect the adaptive `quality` level when adding expensive effects.

## Verifying changes

There is no automated test or lint command. To verify a change:

1. Open `index.html` in a browser, or serve the directory locally.
2. Check the browser console for errors on load and during play.
3. Exercise the changed behavior: start a game on each difficulty, fire, collect power-ups, use a bomb, reach a boss, pause and resume, and die to game over.
4. Check touch controls if the change touches input or layout (use device emulation in dev tools).

If you are able to run a headless browser (for example, Playwright), that is a good way to confirm the game loads without errors. Do not add test frameworks to the repo without asking.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-ib8inq`). Do not push to other branches without explicit permission.
- Commit only when asked, and keep commits focused. Write messages in the imperative mood with a short summary line, for example `Add Sky Fighter: Raiden-style vertical shoot-em-up game`.
- Do not create pull requests unless the user explicitly asks for one.
- Do not commit secrets or local settings files.

## Notes for future edits

- Because everything is in one file, search with `Grep` before editing to avoid duplicate identifiers inside the IIFE.
- When changing a tuning table or a stage/boss rule, check every place it is read (for example, `KILLS_PER_STAGE` is used for stage progression, and the `BOSSES` `hpMul` values feed the boss HP calculation).
- Keep the HUD DOM ids (`score`, `best`, `mult`, `hearts`, `bombs`, `weaponName`, `weaponLvl`, `bossBarFill`, and similar) in sync with the JavaScript that updates them.
