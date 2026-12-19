# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free repository. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single-page HTML5 canvas app.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (inline `<style>`), and JavaScript (one inline `<script>` wrapped in an IIFE). |
| `README.md` | Minimal project readme. |

There is no build system, package manager, test suite, or linter. Nothing needs to be installed.

## Running and testing

- Open `index.html` directly in a browser, or serve the folder with any static server (for example `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser, covering at least: start, shooting, a bomb, a power-up, losing a life, a stage transition, a boss fight, pause/resume, and game over.
- Test on a narrow viewport as well, since touch controls are rendered on small screens.

## Architecture of `index.html`

Everything lives in one file. Keep it that way unless the user asks for a split.

- **DOM references** are grabbed once at the top of the script (`canvas`, `overlay`, HUD elements, touch controls, etc.). Element IDs in the markup are load-bearing; renaming one requires updating the matching `getElementById` call.
- **Persistence** uses `localStorage` with keys prefixed `skyfighter.`:
  - `skyfighter.bestScore`
  - `skyfighter.muted`
  - `skyfighter.difficulty`
  - `skyfighter.reducedMotion`
  
  The current code reads and writes these keys directly. New reads and writes should tolerate storage being unavailable (private windows, blocked storage), for example by wrapping them in try/catch.
- **Configuration tables** near the top of the script drive gameplay. Tune numbers here rather than hard-coding them elsewhere:
  - `DIFFICULTIES` (spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier)
  - `KILLS_PER_STAGE`
  - `THEMES` (per-stage sky palettes; indexed by `(stage - 1) % THEMES.length`)
  - `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`, with `minStage` gating)
  - `BOSSES` (name, colors, `hpMul`; indexed by `(stage - 1) % BOSSES.length`)
  - `BOSS_PATTERNS` (bullet patterns used by bosses)
- **Adaptive quality**: `trackPerf` samples frame time over 45 frames and steps a `quality` level (0 full, 1 medium, 2 low) to keep the frame rate up. New visual effects should respect this level.
- **Audio** is synthesized with the Web Audio API (`beep`, `noiseBurst`, `sfx.*`). `ensureAudio()` must run from a user gesture before any sound plays. Respect the mute setting.
- **Accessibility**: `announce()` writes to the `srLive` live region for screen readers. Reduced-motion mode (`reducedMotion`) dampens screen shake and suppresses hit/bomb flashes. Keep both working when adding features.
- **Game loop**: `update(dt)` advances state, `draw()` renders, and `loop(now)` drives them via `requestAnimationFrame`. Keep logic in `update` and rendering in `draw`; do not mutate game state inside `draw`.
- **Input**: keyboard (arrows/WASD to move, Space to fire, X or Shift for bombs, P or Escape to pause), mouse (move to steer, click to fire), and touch (left-side joystick zone, FIRE and BOMB buttons). When adding a control, update the `#controlsHint` text in the markup and the matching handlers.
- **Scaling**: the game renders at a logical `BASE_W` x `BASE_H` (480 x 720) and `resize()` scales it to the viewport.

## Conventions

- Plain HTML, CSS, and JavaScript only. Do not add frameworks, bundlers, or external dependencies without an explicit request.
- Keep the code in the existing style: `const`/`let`, arrow functions for callbacks, two-space indentation, single quotes, and a 2-space indent inside the IIFE.
- Keep everything inside the existing IIFE and `'use strict'` block. Do not leak globals.
- Prefer small, focused edits over rewrites. The file is large, so read the relevant section before editing.
- Do not commit generated or temporary files.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-40g0rs`). Push only to that branch unless told otherwise.
- Commit messages should be short imperative summaries, with a body when the change needs explanation. Match the style of the existing history (for example, `Add Sky Fighter: ...`).
- Do not open a pull request unless the user asks for one.

## Notes for future changes

- If a change affects gameplay numbers, mention in the commit message which table was changed.
- If a new storage key is added, give it the `skyfighter.` prefix and document it in the Architecture section above.
- If the file grows substantially, consider proposing a split into separate CSS and JS files before doing it, since that changes how the project is served.
