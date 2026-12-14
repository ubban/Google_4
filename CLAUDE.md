# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only game is **Sky Fighter**, a Raiden-style vertical shoot-'em-up rendered on a single `<canvas>`.

| File | Purpose |
|------|---------|
| `index.html` | The entire game: markup, inline CSS (`<style>`), and inline JavaScript (`<script>`). About 1,670 lines. |
| `README.md` | Minimal project README. |

There is no build step, package manager, test suite, or linter. Everything is plain HTML/CSS/JS with no external dependencies.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Code structure of `index.html`

- **Markup / CSS** (lines ~1–421): the `#gameCanvas` canvas, the `#overlay` start/game-over screen, the HUD (score, best, multiplier, weapon level, hearts, bombs, boss bar), touch controls (`#touchControls`, `#moveZone`, `#fireBtn`, `#bombBtn`), and a `#srLive` ARIA live region for screen-reader announcements.
- **Script** (lines ~422–end): one IIFE (`'use strict'`) containing all game logic. There are no modules and no globals.
  - **Config constants**: `DIFFICULTIES` (easy / normal / hard), `KILLS_PER_STAGE` (18), `THEMES` (six sky palettes, one per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled by stage).
  - **Audio**: a lazily created `AudioContext` (`ensureAudio`), with synthesized `beep` and `noiseBurst` effects. Nothing is loaded from disk.
  - **Game state & lifecycle**: `resetGame`, `update(dt)`, `draw()`, `loop(now)` (driven by `requestAnimationFrame`, with `dt` clamped to 50 ms), `loseLife`, `endGame`, `togglePause`.
  - **Weapons & bosses**: `fireWeapon`, `applyPowerUp`, and boss attack patterns in `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring). `updateBoss` and `killBoss` manage the boss fight.
  - **Adaptive quality**: `trackPerf` samples frame times over 45 frames and steps `quality` (0 full, 1 medium, 2 low) up or down to hold roughly 40–56 FPS.
  - **Input**: keyboard (`keydown` / `keyup`, keyed on `e.code`), mouse on the canvas, and a touch joystick plus fire/bomb buttons.

## Controls (keep in sync with the in-game hint)

- Move: mouse, Arrow keys, or WASD
- Fire: Space (hold), or mouse click / hold the FIRE button
- Bomb: X or Shift, or the BOMB button
- Pause: P or Esc
- Mobile: drag left to fly, tap FIRE, tap BOMB

The control text is in the `#controlsHint` element (`index.html`, ~line 417). Update it whenever a binding changes.

## Persistence

Settings and scores use `localStorage` with the `skyfighter.*` prefix:

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

Reduced motion defaults to the `prefers-reduced-motion` media query until the user toggles it. Any new persisted key should use the `skyfighter.` prefix and be declared as a `STORAGE_*` constant near the top of the script.

## Conventions

- **Keep it a single file.** Add new CSS to the `<style>` block and new JS inside the existing IIFE. Do not introduce a build step, bundler, or external dependencies unless the user asks for it.
- **Game tuning lives in constants.** Change difficulty, enemy stats, boss HP multipliers, and stage pacing in `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, and `KILLS_PER_STAGE` rather than inline numbers.
- **Frame-rate-independent updates.** Game logic takes `dt` in seconds. Keep new movement and timers scaled by `dt`.
- **Accessibility.** Announce important state changes through `announce()` (the `#srLive` region). Respect `reducedMotion` for screen shake, flashes, and similar effects. Keep the mobile layout usable.
- **Responsive canvas.** The game uses a fixed logical size (`BASE_W` 480 × `BASE_H` 720) and `resize()` scales it to the viewport. Keep game coordinates in logical units.

## Verifying changes

There are no automated tests. After changing game logic or UI:

1. Open `index.html` in a browser (or serve it locally) and check the console for errors.
2. Play through a start, a stage clear, a boss fight, and a game over.
3. Check the touch layout at phone width, and toggle mute, difficulty, and reduced motion.
4. Confirm the best score persists across a page reload.

## Git

- Default development branch for this session: `claude/gifted-tesla-c3zhkd`.
- Commit messages should be short and descriptive, in the imperative mood (for example, "Add boss telegraph warning").
