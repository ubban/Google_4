# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single-page HTML5 canvas game.

- `index.html` — the entire game: markup, CSS (`<style>` block), and JavaScript (one IIFE in a `<script>` block near the end). There is no build step, no bundler, and no external dependencies.
- `README.md` — minimal placeholder.

There is no test suite, linter, or package manager configured.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`). No install step is needed.

## Code layout inside `index.html`

The script is organized by `// ---------- Section ----------` comment headers. Key pieces:

- **DOM refs** — all `getElementById` lookups at the top of the IIFE. Element IDs must match the markup.
- **Persistence** — `localStorage` keys are namespaced `skyfighter.*` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Always wrap reads/writes so the game still works if storage is unavailable.
- **Tuning tables** — `DIFFICULTIES`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`, and `KILLS_PER_STAGE`. Balance changes usually belong here rather than in update logic.
- **Audio** — Web Audio synthesis (`beep`, `noiseBurst`, `ensureAudio`). No audio files. Respects the mute toggle.
- **HUD** — hearts, bombs, weapon label, combo pop, stage banner, boss bar, screen shake, and flash effects. Screen-reader announcements go through `announce()` into the `srLive` region.
- **Input** — keyboard (arrows/WASD, Space fire, X/Shift bomb, P/Esc pause), mouse (move to steer, click to fire), and touch (left-side joystick, FIRE and BOMB buttons).
- **Game state** — `resetGame()`, `update(dt)`, `draw()`, and a `requestAnimationFrame` loop `loop(now)`. Pause is handled by `togglePause()`.
- **Entities** — enemies (`spawnEnemy`), bosses (`spawnBoss`, `drawBossShip`), power-ups (`maybeSpawnPowerUp`, `applyPowerUp`), bullets and boss patterns (`fireWeapon`, `fireRadial`), explosions, and the kill-chain score multiplier (`addScore`, `breakChain`).

Rendering uses a fixed logical resolution of **480×720** (`BASE_W`, `BASE_H`); `resize()` scales the canvas to fit the window (capped at 1.6×). Game logic and drawing should stay in these logical coordinates.

## Conventions

- Keep the game as a single self-contained `index.html` unless the user asks for a restructure. Don't introduce a build system or external dependencies without asking.
- Match the existing style: `const` by default, two-space indentation, arrow functions for callbacks, and section comment headers.
- Use `dt`-based movement in `update()` so behavior is frame-rate independent.
- Respect the `reducedMotion` setting when adding new screen-shake, flash, or particle effects.
- Keep touch and keyboard/mouse input paths in parity when adding new controls.
- Any new persisted setting should use the `skyfighter.` key prefix and a safe `localStorage` wrapper.

## Verifying changes

There are no automated tests. For gameplay or UI changes:

1. Open `index.html` in a browser (or use the Playwright setup if available) and confirm the game loads without console errors.
2. Play through a start, a few kills, a bomb, pause/resume, and a game over to confirm the affected code path.
3. Check the layout at a phone-sized viewport if the HUD or overlay changed.

## Git

- Development branch for this work: `claude/gifted-tesla-v2hvg8`. Commit and push there; don't push to other branches without explicit permission.
- Don't open a pull request unless the user asks for one.
