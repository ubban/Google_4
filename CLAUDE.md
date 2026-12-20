# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Sky Fighter is a Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas game. The whole game lives in `index.html` (inline `<style>` and one inline `<script>`). There is no build step, no bundler, no package manager, and no test suite. `README.md` is a placeholder.

## Repository layout

- `index.html`: the entire game (markup, CSS, and JavaScript).
- `README.md`: minimal project readme.
- `CLAUDE.md`: this file.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server. No install step is needed.

## Architecture notes (`index.html`)

- Everything runs inside one IIFE in the inline script. Game state is held in module-level `let` variables, and `update(dt)` / `draw()` are driven by `loop(now)` via `requestAnimationFrame`.
- Tuning lives in constants near the top of the script:
  - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn timing, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier.
  - `KILLS_PER_STAGE`: kills required before a stage boss warning and fight.
  - `THEMES`: per-stage sky, cloud, and sun palettes, plus stage names.
- Adaptive quality: `trackPerf` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low) when the frame rate drops or recovers.
- Boss attacks are separate pattern functions (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`), dispatched from `updateBoss`.
- Audio is synthesized with the Web Audio API (`beep`, `noiseBurst`, `sfx.*`). Audio is initialized lazily through `ensureAudio()` on the first user gesture.
- Persisted settings use `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every access should stay wrapped so the game still works when storage is unavailable.

## Controls

- Keyboard: arrow keys or WASD to move, Space (or hold) to fire, `X` / Shift to drop a smart bomb, `P` / Escape to pause.
- Touch: on-screen joystick zone, fire button, and bomb button.
- Mouse: move the pointer over the canvas to steer; mouse button fires.

## Conventions

- Keep the game as a single self-contained file unless the user asks for a restructure. Do not introduce a build step or external dependencies without asking.
- Keep new tuning values in the existing constant tables rather than hard-coding them in logic.
- Respect the `reducedMotion` setting when adding animations or screen effects (see the `body.reduced-motion` rules in the CSS).
- Preserve mobile behavior: `touch-action: none` on the page and controls, and the `env(safe-area-inset-*)` offsets used by the HUD.
- Test changes by opening the game in a browser and playing through at least one stage transition and a boss fight, since there are no automated tests.

## Git

- Development branch for this work: `claude/gifted-tesla-in512e`.
- Do not open pull requests unless the user asks for one.
