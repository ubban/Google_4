# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single self-contained HTML5 canvas page.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS, and JavaScript in one file (~1,670 lines). |
| `README.md` | Placeholder readme (title only). |
| `CLAUDE.md` | This file. |

There is no build step, no package manager, no bundler, no framework, and no test suite. Do not introduce any of these unless the user asks.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Architecture of `index.html`

Everything lives in one inline `<style>` block and one inline `<script>` block. The script is a single IIFE (`'use strict'`), so no globals are exposed.

- **DOM references** are grabbed once at the top of the script (`canvas`, `overlay`, HUD elements, touch controls, buttons).
- **Config constants** sit near the top of the script and drive gameplay:
  - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rates, enemy speed, enemy fire chance, starting lives, bombs, and boss HP multiplier.
  - `KILLS_PER_STAGE`: kills needed to advance a stage.
  - `THEMES`: sky gradient, cloud, and sun palettes per stage (cycled).
  - `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`): stats, score, and `minStage` gating.
  - `BOSSES`: six boss designs with colors and `hpMul`.
  - `BOSS_PATTERNS`: bullet-pattern functions (`fireRadial`, `fireAimedSpread`, `fireSpiralBurst`, etc.).
- **Persistence** uses `localStorage` with keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every access must stay wrapped so the game still works when storage is unavailable.
- **Game loop**: `loop(now)` → `update(dt)` → `draw()`. `update` handles movement, collisions, spawning, weapons, power-ups, and boss logic. `draw` renders everything to the canvas.
- **Input** is handled in three places: keyboard (`keydown`/`keyup` on `window`), mouse on the canvas, and touch (virtual joystick on the left, FIRE and BOMB buttons).
- **Audio** is synthesized with the Web Audio API (`beep`, `noiseBurst`); no audio files are shipped. `ensureAudio()` must run from a user gesture before sound plays.
- **HUD and accessibility**: text HUD elements, a polite `aria-live` region (`srLive`) via `announce()`, a reduced-motion toggle (`skyfighter.reducedMotion`, defaulting to the OS `prefers-reduced-motion` setting) that tones down screen shake and flash effects, and safe-area-aware HUD positioning via `env(safe-area-inset-*)`.

### Controls (for reference when changing input code)

- Keyboard: arrows or WASD to move, Space to fire, X or Shift for bomb, P or Esc to pause.
- Mouse: move to steer, click to fire.
- Touch: drag the left zone to fly, tap FIRE, tap BOMB.

## Conventions

- **Keep it one file.** Add new markup, styles, and script to `index.html` unless there is a clear reason to split. If you do split, reference the new files with relative paths and keep them at the repo root or in a clearly named subfolder.
- **Stay in vanilla JS and the Canvas 2D API.** Match the existing style: `const`/`let`, arrow functions for callbacks, 2-space indentation, single quotes in JS, and semicolons.
- **Tune gameplay through the config objects**, not by hard-coding numbers in `update`/`draw`. New enemies, bosses, or themes should be added to the existing tables.
- **Respect the existing `skyfighter.*` storage keys.** Changing a key orphans users' saved best score, mute, and difficulty settings; only do it deliberately and mention it.
- **Preserve mobile behavior.** The layout must work on phone-sized viewports with touch controls. Test touch changes in a narrow viewport, not only on desktop.
- **Preserve accessibility hooks**: `announce()` for state changes, and the reduced-motion setting for shake, flash, and similar effects.

## Verification

Since there is no automated test suite, verify changes by:

1. Opening `index.html` (or serving it) and checking the browser console for errors.
2. Playing through at least one full stage, including a boss fight, after gameplay changes.
3. Checking the pause menu, game-over overlay, and best-score persistence after reload.
4. Checking touch controls with a mobile-sized viewport after input or layout changes.

If you have a headless browser available (for example Playwright with a pre-installed Chromium), a short scripted smoke test that loads the page and checks for console errors is a good addition, but do not add test tooling to the repo without asking.

## Git

- Development branch for this session: `claude/gifted-tesla-wfxhvc`. Push there; do not push to other branches without explicit permission.
- Write clear commit messages that describe the gameplay or code change. Match the existing style of the history (imperative subject line, then a short body explaining the why).
- Do not create pull requests unless the user explicitly asks for one.
- Do not commit secrets or local configuration files.

## Keeping this file current

Update this CLAUDE.md when you change the structure of the project, for example when adding a file, splitting `index.html`, adding a build or test step, or changing storage keys or controls. Keep it factual and short; it should describe what is in the repo now, not plans.
