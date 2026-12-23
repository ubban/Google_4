# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a single-page, dependency-free HTML5 game called **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The entire game lives in `index.html`: markup, CSS, and one inline `<script>` IIFE. `README.md` is a placeholder and contains no setup steps.

There is no build system, package manager, test suite, or bundler. Do not add one unless asked.

## Repository layout

- `index.html` — the whole game (~1,670 lines).
  - Lines ~10–420: inline `<style>` and HTML (HUD, overlay, touch controls, pause/settings UI).
  - Lines ~422–1669: inline `<script>` wrapped in `(function () { 'use strict'; ... })();`.
- `README.md` — placeholder.
- `CLAUDE.md` — this file.

## Running locally

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`). No install step is needed.

## Architecture (inside `index.html`)

The script is one closure with a fixed-timestep-style loop driven by `requestAnimationFrame`:

- **Loop:** `loop(now)` clamps `dt` to 0.05s, then calls `update(dt)` and `draw()` when the game is running and not paused.
- **Rendering:** all drawing uses a 2D canvas context. The logical resolution is `BASE_W × BASE_H = 480 × 720`; `resize()` scales the canvas to fit the viewport (max scale 1.6).
- **Key data tables** (defined near the top of the script):
  - `DIFFICULTIES` — `easy` / `normal` / `hard`, controlling spawn rate, enemy speed, shot chance, starting lives and bombs, and boss HP multiplier.
  - `KILLS_PER_STAGE = 18` — kills needed before a stage boss spawns.
  - `THEMES` — background palettes (daylight, sunset, night) that cycle by stage.
  - `ENEMY_TYPES` — `grunt`, `interceptor` (weaving), `tank` (multi-hit).
  - `BOSSES` — a 6-design roster (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN) that cycles by stage, each with colors and an `hpMul`.
  - `BOSS_PATTERNS` — per-boss attack patterns (radial, aimed fan, columns, spiral, homing, cross, double ring, and so on). Boss attacks are preceded by a telegraph flash.
- **Persistence:** `localStorage` keys are prefixed `skyfighter.` — `bestScore`, `muted`, `difficulty`, `reducedMotion`. Keep this prefix and these names stable, because they are user data.
- **Audio:** `ensureAudio()` lazily creates an `AudioContext` on first user gesture. Sound effects are synthesized via `beep()` and `noiseBurst()`; there are no audio files.
- **Input:** keyboard (arrows/WASD move, Space fire, X/Shift bomb, P/Esc pause), mouse on the canvas (steer and click to fire), and touch (left-side joystick drag, FIRE and BOMB buttons).
- **Accessibility:** a `prefers-reduced-motion` toggle (`reducedMotion`, `body.reduced-motion`) and an `aria-live` region (`srLive`, via `announce()`).

## Conventions

- **Stay with vanilla JavaScript and HTML5 canvas.** Do not introduce frameworks, bundlers, or external runtime dependencies. Loading remote assets is also out of scope.
- **Keep it a single file** unless the user explicitly asks to split it. If you do split it, update this file's layout section.
- **Keep the IIFE and `'use strict'`.** Do not leak globals.
- **Preserve `localStorage` keys** listed above. Renaming them silently resets players' saved best score and settings.
- **Preserve the touch and mouse paths** when changing input. Mobile play depends on `touch-action: none` and `preventDefault()` on the touch buttons.
- **Match existing style:** 2-space indentation, single quotes in JS, `const`/`let`, arrow callbacks, and small named helper functions.
- **Balance changes through the data tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `KILLS_PER_STAGE`) rather than hard-coding numbers in logic.

## Verification

There is no automated test suite. Verify behavior by running the game and exercising it:

- For headless checks, use the pre-installed Playwright/Chromium (`require('playwright').chromium.launch()`). Load the page over a local static server, drive input, and watch for console errors.
- Check the paths you touched: firing, collisions, weapon and bomb pickups, boss spawn and death, stage advance, game over, pause, and the mute, difficulty, and motion toggles.
- Confirm there are no console errors during a run.
- Take screenshots at a desktop viewport and a phone-sized viewport (touch controls) when changing layout or HUD.

If you cannot run the game, say so, and limit yourself to changes you can verify by reading the code.

## Git

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-jukf71`). Do not push to `main` without explicit permission.
- Commit messages should describe the gameplay or code change, with a short body if the change is non-trivial.
- Do not create pull requests unless explicitly asked.
