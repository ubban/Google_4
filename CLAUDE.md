# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser as a single self-contained HTML file.

## Repository layout

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–361), and JavaScript (`<script>`, ~lines 422–end). No build step, no external dependencies.
- `README.md` — minimal project readme.
- `CLAUDE.md` — this file.

## Running the game

No build, install, or package manager is involved. Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

There is currently no test suite, linter, or CI configuration. Verify changes by playing the game in a browser.

## Game architecture (inside `index.html`)

The script is plain global JavaScript with no modules. Key pieces, roughly in file order:

- **Config constants** — `DIFFICULTIES` (spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), and `BOSSES`.
- **Persistence** — `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). The current reads and writes are not wrapped in try/catch, so storage-blocked browsers can throw at startup; guard any new access.
- **Audio** — lazily created `AudioContext` via `ensureAudio()`, with `beep()` and `noiseBurst()` helpers. Audio must only start after a user gesture.
- **Input** — keyboard (arrows/WASD-style movement via `keys[e.code]`, Space to fire, `X`/Shift for bombs, `P`/Escape to pause) and touch (joystick in `moveZone`, fire and bomb buttons in `actionZone`), plus pointer handling through `canvasPointFromEvent`.
- **Layout** — `resize()` scales a fixed `BASE_W × BASE_H` (480 × 720) logical canvas to the viewport.
- **Game state and loop** — `resetGame()` initializes state, `update(dt)` advances the simulation, `draw()` renders, and `loop(now)` drives the frame cycle via `requestAnimationFrame`.
- **Bosses** — `BOSS_PATTERNS` define bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring); `updateBoss` and `killBoss` manage them.
- **Power-ups** — `maybeSpawnPowerUp` spawns `life`, `bomb`, and `weapon` pickups; `applyPowerUp` handles their effects.
- **Rendering** — procedural canvas drawing (`drawPlane`, `drawBossShip`, `drawClouds`). There are no image assets.
- **Accessibility** — a `reducedMotion` setting governs screen shake and flashes; `announce()` writes to the `#srLive` live region.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split it. Adding separate files means updating this document and the layout section above.
- Follow the existing style: 2-space indentation, `const`/`let`, single quotes in JS, and named constants for tunable numbers (put new tuning values in `DIFFICULTIES` or a similar config object rather than hard-coding them).
- Keep the game dependency-free. Do not add frameworks, bundlers, or CDN scripts without a discussed reason.
- Preserve mobile support: the layout must work at phone width, and touch controls must keep working alongside keyboard input.
- New `localStorage` keys should use the `skyfighter.` prefix and be wrapped in try/catch.
- Ensure audio is started only from a user gesture (see `ensureAudio()`).

## Working in this repo

- Develop on the branch specified for the session; do not push to other branches without explicit permission.
- Commit messages should be short and imperative, describing what changed.
- Do not create pull requests unless explicitly asked.
