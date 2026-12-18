# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up game built as a single-file HTML5 canvas app.

- `index.html` — the entire game: markup, inline `<style>`, and one inline `<script>` (an IIFE). No build step, no bundler, no dependencies.
- `README.md` — minimal project readme.

There is no package manager, test suite, linter, or CI configuration in the repo today.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server` and visit `http://localhost:8000`). No install step is needed.

## Code layout inside `index.html`

The script is organized into commented sections. Key constants and systems:

- **Canvas and scaling** — fixed logical size `BASE_W = 480`, `BASE_H = 720`; `resize()` scales the canvas to fit the window (capped at 1.6x).
- **Difficulty** — `DIFFICULTIES` (`easy` / `normal` / `hard`) controls spawn rates, enemy speed, shoot chance, starting lives and bombs, and boss HP multiplier.
- **Stages** — `KILLS_PER_STAGE = 18`; each stage ends in a boss fight. `THEMES` supplies per-stage sky palettes; `BOSSES` supplies boss visuals and HP multipliers; `BOSS_PATTERNS` holds bullet patterns.
- **Enemies** — `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`) with `minStage` gating.
- **Persistence** — `localStorage` keys are prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Any new persisted setting should follow this prefix and be wrapped so the game still works if storage is unavailable.
- **Audio** — Web Audio API synthesized sound effects (`beep`, `noiseBurst`); no audio asset files. `ensureAudio()` must be called from a user gesture.
- **Input** — keyboard (move: arrows / WASD; fire: Space; bomb: X or Shift; pause: P or Esc), plus touch joystick and canvas touch handling for mobile.
- **Main loop** — `requestAnimationFrame` loop in `loop()`; `dt` is clamped to 50 ms. `update(dt)` handles logic and `draw()` handles rendering.

## Conventions

- Keep the game as a single self-contained HTML file unless the user asks for a restructure. Do not introduce a build tool or framework without explicit approval.
- Preserve the existing style: `const` for tuning tables, camelCase identifiers, `SCREAMING_CASE` for constants, and short section comments (`// ---------- Section ----------`).
- Gameplay tuning belongs in the constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coded in logic.
- Keep the layout working at phone width and with touch input; the viewport meta disables zoom and `touch-action: none` is set on the canvas.
- Respect the reduced-motion setting when adding screen shake, flashes, or other motion effects.

## Verifying changes

Since there are no automated tests, verify gameplay changes by loading `index.html` in a browser and playing through:

1. Title overlay starts a run; movement, firing, and bombs respond.
2. Pause (P / Esc) freezes the game and resumes correctly.
3. Clearing 18 kills triggers the boss, and defeating it advances to the next stage.
4. Losing all lives shows the game-over screen and updates the best score in `localStorage`.
5. Mute, difficulty, and reduced-motion toggles persist across reloads.
6. Layout still fits at a narrow (phone-width) viewport.

If a browser is not available, say so explicitly rather than claiming the change was verified.

## Git

- Develop on the branch assigned for the session; do not push to other branches without permission.
- Do not open pull requests unless explicitly asked.
