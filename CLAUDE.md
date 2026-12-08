# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo (`ubban/Google_4`) is a small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up.

- The entire game is a single file: `index.html` (~1,670 lines). It contains inline `<style>`, the HTML/UI markup, and one inline `<script>` IIFE that runs the game on a `<canvas id="gameCanvas">`.
- `README.md` is a placeholder with no setup instructions.
- There is no build step, package manager, test suite, linter, or CI config. Nothing needs to be installed.

## Running and testing

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`) and browse to it.
- There are no automated tests. Verify changes by playing the game in a browser, and check both desktop (keyboard) and touch layouts. The page is designed for phone width with a 16px gutter and no horizontal scroll.
- For end-to-end checks, Playwright is pre-installed in cloud sessions (see the environment notes); do not reinstall it.

## Architecture (inside `index.html`)

Everything below lives in the single inline script. Key pieces, in file order:

- **Config tables**: `DIFFICULTIES` (easy/normal/hard: spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six sky palettes cycled by stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six named bosses, cycled per stage with an HP multiplier).
- **Persistence**: `localStorage` keys prefixed `skyfighter.` — `bestScore`, `muted`, `difficulty`, `reducedMotion`. All reads/writes are direct and unguarded, so keep them simple and do not assume they are available in every context.
- **Audio**: a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, and an `sfx` object). Audio is created lazily on the first user gesture; keep it that way to satisfy browser autoplay rules.
- **Adaptive quality**: `trackPerf` samples frame times over 45 frames and steps a `quality` level (0 full, 1 medium, 2 low) up or down to protect frame rate.
- **Input**: keyboard (arrows/WASD to move, Space or hold to fire, X/Shift to bomb, P/Escape to pause), mouse (canvas follow and click-to-fire), and touch (virtual joystick in `moveZone`, `fireBtn`, `bombBtn`). Input state is in the `keys` map and the `firing` flag.
- **Scaling**: `resize()` keeps a fixed internal resolution of 480×720 (`BASE_W`/`BASE_H`) and scales the canvas CSS size to fit the window (max scale 1.6).
- **Game state**: `player` (position, cooldown, weapon `vulcan` or `laser`, level, invulnerability), plus arrays for enemies, bullets, power-ups, and explosions. `resetGame()` initializes it all.
- **Loop**: `update(dt)` runs game logic each frame, `draw()` renders, and `loop(now)` drives both via `requestAnimationFrame`.
- **Bosses**: `spawnBoss`, `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring), `updateBoss`, and `killBoss`, which advances the stage.
- **Game over and pause**: `loseLife`, `endGame`, and `togglePause`. Game over also updates the best score and the screen reader announcement.

Accessibility hooks to preserve: the `srLive` live region (via `announce()`), the `reduced-motion` body class and toggle (which also reduces screen shake and flashes), and labelled buttons.

## Conventions

- Keep the project as a single self-contained HTML file unless the user asks to split it. Do not introduce a build tool, framework, or package manager without explicit request.
- Match the existing style: 2-space indentation, `const`/`let`, arrow functions for callbacks, and section comments written as `// ---------- Name ----------`.
- Keep game tuning values in the existing config tables rather than scattering magic numbers.
- Any new UI state that should survive a reload uses the `skyfighter.` localStorage prefix.
- Respect `reducedMotion` for any new screen shake, flashes, or large motion effects.

## Git

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-gcugvz`). Do not push to other branches without permission.
- Do not open pull requests unless the user explicitly asks.
