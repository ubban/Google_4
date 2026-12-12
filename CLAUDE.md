# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a small, dependency-free front-end project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single HTML5 canvas page.

| Path | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`, ~lines 10–362), canvas element, and inline JavaScript (`<script>`, starts ~line 422). |
| `README.md` | Minimal placeholder. |

There is no build step, package manager, test suite, or linter configured.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server` and visit `http://localhost:8000`). No install step is needed.

## Code architecture (inside `index.html`)

The game script is wrapped in a single IIFE with `'use strict'`. Everything is a closure-scoped `const`/`let`/`function`; nothing is exported to `window`.

- **DOM references**: grabbed once at the top of the script (`canvas`, HUD elements, overlay, touch controls, buttons).
- **Tuning tables** (edit these first when balancing):
  - `DIFFICULTIES` — per-difficulty spawn rates, enemy speed, shoot chance, starting lives/bombs, boss HP multiplier.
  - `KILLS_PER_STAGE` — kills needed to advance a stage.
  - `THEMES` — sky/cloud/sun palettes cycled per stage.
  - `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS` — enemy and boss definitions and bullet patterns (radial, spread, spiral, cross, homing, double ring, etc.).
- **Game loop**: `update(dt)` advances state, `draw()` renders, and `loop(now)` is driven by `requestAnimationFrame`. Keep update and draw separate.
- **Persistence**: `localStorage` keys are prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every read/write is a plain call with no try/catch; keep that in mind if you touch them in a context where storage may be blocked.
- **Audio**: Web Audio API, created lazily by `ensureAudio()` on the first user gesture. Sound effects are synthesized (`beep`, `noiseBurst`); there are no audio files.
- **Input**:
  - Keyboard: arrows/WASD-style movement via `keys[e.code]`; `Space` fires; `X` / `Shift` drop a bomb; `P` / `Esc` pause.
  - Touch: joystick in `moveZone`, plus fire and bomb buttons shown when the device is touch-capable.
  - Pointer coordinates are mapped to the 480×720 logical canvas (`BASE_W`, `BASE_H`) by `resize()` and `canvasPointFromEvent()`.
- **Accessibility**: a live region (`srLive`) is updated through `announce()`. Reduced motion defaults to `prefers-reduced-motion` unless the user has toggled it. When on, `screenShake()` scales magnitude to 15% and caps duration at 0.1s, and the hit/bomb flash effects are skipped.

## Conventions

- Keep the game as a single self-contained `index.html` unless the user asks for a split. Do not add a bundler, framework, or npm dependencies without being asked.
- Use `const`/`let`, `'use strict'` semantics, and the existing 2-space indentation style.
- Gameplay numbers belong in the tuning tables above, not inline magic numbers.
- Preserve the mobile constraints: `touch-action: none` on interactive elements, `viewport-fit=cover`, and the pill-style HUD layout.
- Preserve `prefers-reduced-motion` and mute/difficulty persistence when changing effects or settings.

## Verification

No automated tests exist. To verify a change:

1. Load `index.html` in a browser and check the console for errors.
2. Play through at least one stage, including a boss fight, and use a bomb.
3. Toggle pause, mute, difficulty, and reduced motion, then reload to confirm the settings persist.
4. For layout changes, check a narrow (phone-width) viewport as well as desktop.

If a headless browser is available, a Playwright script that loads the page and checks for `pageerror` events is a quick smoke test.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-f69hsk`).
- Commit with clear, imperative messages describing the gameplay or code change.
- Do not open pull requests unless the user asks for one.
