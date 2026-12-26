# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only substantive content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a single self-contained HTML5 canvas page.

Files:

- `index.html` (~1,670 lines): the entire game. CSS is in one `<style>` block, markup follows, and all game logic is in one IIFE inside a single `<script>` block.
- `README.md`: a one-line placeholder. It has no build or run instructions.

There is no build system, package manager, test suite, linter, or backend. Nothing needs to be installed.

## Running and testing

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser, and check both desktop (keyboard) and touch layouts when touching input or layout code.
- Keep the game runnable as a single file. Do not split it into modules or add a bundler unless the user asks for that.

## Architecture of `index.html`

The script is organized as sections, each marked with a `// ---------- Name ----------` comment:

- **DOM references**: all elements are looked up once at the top of the IIFE by id.
- **Storage keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` in `localStorage`. Changing a key or its format loses player data, so treat them as a stable contract.
- **Adaptive performance**: `trackPerf` samples frame time and moves a `quality` level (0 full, 1 medium, 2 low) to keep the frame rate up.
- **Tuning tables**:
  - `DIFFICULTIES` (`easy`, `normal`, `hard`) controls spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier.
  - `KILLS_PER_STAGE` sets how many kills advance a stage.
  - `THEMES` holds the sky palettes that cycle with stage.
  - `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`) defines size, HP, speed, score, and the earliest stage each appears.
  - `BOSSES` defines the six boss designs and HP multipliers. `BOSS_PATTERNS` defines their attack patterns.
- **Audio**: a Web Audio API synth (`beep`, `noiseBurst`, and named `sfx.*` helpers). `ensureAudio()` creates the `AudioContext` on the first user gesture, which browsers require.
- **Input**: keyboard (`keys` map, keyed by `KeyboardEvent.code`), a virtual joystick and fire/bomb buttons for touch, and mouse move/click on the canvas.
- **Game state**: `resetGame()` initializes state. `update(dt)` advances the simulation, and `draw()` renders it. `loop(now)` runs both through `requestAnimationFrame`, with `dt` capped at 0.05 s.
- **Weapons and power-ups**: `fireWeapon()` implements the Vulcan and Laser weapons, each with 3 levels. `applyPowerUp()` handles weapon level, bomb, and extra life.
- **Bosses**: `spawnBoss()`, `updateBoss()`, `killBoss()`, and the `fire*` pattern helpers.
- **Lifecycle**: `loseLife()`, `endGame()`, and `togglePause()`. The overlay card (`overlay`) is reused for title, pause, and game-over screens.

### Controls

- Move: arrow keys or WASD. Touch uses the on-screen joystick.
- Fire: hold the fire button or mouse button. Space is also prevented from scrolling the page.
- Bomb: `X` or either Shift key, or the bomb button.
- Pause: `P` or `Escape`.

### Accessibility

- The `prefers-reduced-motion` media query sets the default for the reduced-motion setting. Reduced motion cuts screen shake and hit flashes, and users can override it with the toggle button.
- Status changes are announced through the `srLive` live region (`announce()`).

### Rendering

- The logical canvas is fixed at 480 x 720. `resize()` scales it to fit the window, up to 1.6x, while keeping the CSS size at whole pixels.
- Game coordinates are in logical pixels. Do not use CSS pixel sizes in game logic.

## Conventions

- Keep the single-file structure: HTML, CSS, and JS stay in `index.html`.
- Keep the existing style: an IIFE with `'use strict'`, `const` by default, short helper functions, and section comments.
- Put tuning values in the existing tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) instead of hard-coding them in the update loop.
- Do not add dependencies, CDN links, or external assets unless the user asks for them. The game works offline as-is.
- Any new `localStorage` key should use the `skyfighter.` prefix.
- When you change gameplay, check stage progression, the boss fight, game over, and the best-score update. These paths interact.

## Git workflow

- Develop on the branch assigned to the session. Do not push to other branches without permission.
- Do not create pull requests unless the user asks.
- Commit messages should describe the change in plain language. Recent history uses a short summary line followed by a bulleted body.
