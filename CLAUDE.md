# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas game.

- `index.html` — the entire game: HTML, inline CSS (`<style>`), and one inline JavaScript IIFE (`<script>`) that holds all game logic, rendering, input, and audio.
- `README.md` — placeholder; currently just the project name and a stray timestamp.

There is no build step, package manager, bundler, test suite, or linter. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server` from the repo root) and visit it on localhost. No install step is needed.

## Code structure of `index.html`

The script is one IIFE. Key regions, in file order:

- **Config constants**: `STORAGE_*` keys, `DIFFICULTIES` (easy/normal/hard tuning: spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (sky palettes per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six boss definitions).
- **Persistence**: best score, mute, difficulty, and reduced-motion preference are stored in `localStorage` under `skyfighter.*` keys. Keep reads and writes tolerant of missing values.
- **Audio**: a lazily created `AudioContext` (`ensureAudio`), with `beep` / `noiseBurst` helpers and per-event SFX. Audio starts only after a user gesture.
- **Setup and input**: `resize()` fits a `BASE_W × BASE_H` (480×720) logical canvas into the viewport; keyboard handlers, a touch joystick (`joystickStart/Move/End`), a fire button, a bomb button, and mouse steering.
- **Game state**: `resetGame()` initializes state. `update(dt)` advances the simulation; `draw()` renders each frame; `loop(now)` drives both via `requestAnimationFrame`.
- **Weapons and bombs**: `fireWeapon()` (Vulcan and Laser, each with power levels), `useBomb()` (clears the screen and damages bosses).
- **Bosses**: `spawnBoss()`, `updateBoss()`, `killBoss()`, and the `BOSS_PATTERNS` array of bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring).
- **Power-ups**: `maybeSpawnPowerUp()` and `applyPowerUp()` — `life`, `bomb`, `weapon`.
- **Flow**: stages advance every `KILLS_PER_STAGE` kills; `loseLife()`, `endGame()`, and `togglePause()` handle state transitions.

## Controls (keep the in-game hint in sync)

- Desktop: mouse to steer and click to fire; Arrow keys / WASD to move; Space to fire; X or Shift for a bomb; P or Esc to pause.
- Mobile: drag on the left to fly; tap FIRE; tap BOMB.

If you change a control, update both the `#controlsHint` text in the HTML and the handlers in the script.

## Conventions

- Keep the game as a single self-contained `index.html` unless the user asks for a split. Do not introduce external libraries or CDN assets.
- Keep the existing style: 2-space indentation in the script, constants in `UPPER_CASE`, DOM references in camelCase, and helpers as inner functions of the IIFE rather than globals.
- Preserve the mobile-first layout: `touch-action: none`, safe-area insets (`env(safe-area-inset-*)`), and the viewport meta tag. Check that changes still work at phone width.
- Respect `prefers-reduced-motion` and the in-game reduced-motion toggle when adding screen shake, flashes, or particle effects.
- Balance changes belong in the `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, or `BOSS_PATTERNS` tables where possible, rather than hard-coded numbers in the update loop.

## Verifying changes

There are no automated tests. After changing game logic or rendering:

1. Load `index.html` in a browser and start a game.
2. Exercise the affected path: shooting, bombs, a power-up pickup, a stage transition, a boss fight, pause/resume, and game over.
3. Check the mobile layout with a narrow viewport if the HUD, overlay, or touch controls changed.
4. Confirm the browser console shows no errors.

Run the check yourself when you can, and say clearly in your summary when you could only verify by reading the code.

## Git

- Development branch for this work: `claude/gifted-tesla-hm9qx9`. Push with `git push -u origin <branch>`.
- Commit messages should describe the gameplay or code change in the imperative mood.
- Do not open a pull request unless the user asks for one.
