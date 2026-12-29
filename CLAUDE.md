# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A single-page HTML5 canvas game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up.

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–362), canvas and HUD/overlay DOM (~lines 363–421), and one inline `<script>` IIFE (~lines 422–end) containing all game logic.
- `README.md` — placeholder; no real project documentation yet.

There is no build step, package manager, bundler, test suite, or linter. Do not add tooling unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the folder with any static server (e.g. `python3 -m http.server`).
- Verify changes by playing the game in a browser. Automated checks are not set up in this repo; if you need one, use Playwright (pre-installed in the cloud environment) and say so rather than assuming a test command exists.
- Test both desktop (keyboard) and touch layouts when touching input or HUD code.

## Code layout inside the script

All state and logic live in one closure. Key sections, in file order:

- **DOM refs and storage keys** — `STORAGE_*` constants use the `skyfighter.*` prefix (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Keep this prefix; changing it resets players' saved data.
- **Adaptive quality** — `trackPerf` drops `quality` (0 full / 1 medium / 2 low) when frame time is high and restores it when there is headroom.
- **Config tables** — `DIFFICULTIES` (spawn rates, enemy speed/shot chance, lives, bombs, boss HP multiplier), `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (six bosses, cycled per stage), `KILLS_PER_STAGE` (18).
- **Audio** — Web Audio synthesis (`beep`, `noiseBurst`); no audio files. `ensureAudio` must run from a user gesture.
- **Input** — keyboard (`keys[e.code]`), touch joystick and fire/bomb buttons, and mouse/pointer via `canvasPointFromEvent`.
- **Game state** — `resetGame`, `update(dt)`, `draw()`, and the `loop(now)` RAF loop. `update` handles spawning, collisions, scoring, and power-ups. `draw` handles all rendering.
- **Weapons** — `fireWeapon` fires one of two weapons, `vulcan` or `laser`, each with power levels. A `weapon` pickup goes through `applyPowerUp`, which toggles between them.
- **Bombs** — `useBomb` clears enemy bullets and enemies on screen and damages bosses.
- **Bosses** — `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring) driven by `updateBoss`; `killBoss` advances the stage.
- **Power-ups** — `maybeSpawnPowerUp` drops `life`, `bomb`, or `weapon` pickups from destroyed enemies.

## Controls (for reference when changing input code)

- Move: arrow keys or WASD; mouse/pointer on the canvas; touch joystick.
- Fire: hold Space (or the fire button).
- Bomb: `X` or Shift (or the bomb button).
- Pause: `P` or `Escape`.
- Mute, reduced-motion, and difficulty are toggled from the HUD and persisted to `localStorage`.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. The single-file layout is intentional.
- Match the existing style: 2-space indentation, `const`/`let`, arrow functions for callbacks, no external dependencies.
- Game tuning values live in the config tables at the top of the script. Prefer changing those over hard-coding numbers in logic.
- Respect `reducedMotion` and `quality` when adding visual effects (particles, shake, flashes).
- Keep accessibility hooks intact: the `srLive` live region is used by `announce()` for screen-reader updates.
- Do not remove the `preventDefault` on Space and touch fire/bomb buttons; without it the page scrolls or the buttons misfire on mobile.

## Git

- Development branch for this work: `claude/gifted-tesla-kqe8cm`. Do not push to other branches without explicit permission.
- Do not open pull requests unless the user asks.
