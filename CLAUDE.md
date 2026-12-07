# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser as a single self-contained HTML5 canvas page.

- `index.html` — the entire game: markup, CSS, and JavaScript in one file (~1,670 lines).
- `README.md` — a one-line title. It is a placeholder and has no setup or usage docs.

There is no build step, package manager, bundler, test suite, linter, or CI configuration. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static file server (for example `python3 -m http.server` from the repo root). No install step is needed.

## Architecture of `index.html`

The file has three parts, in order: `<style>` (lines 10–359), the markup starting at `<body>` (line 361) with `<canvas id="gameCanvas">` and the HUD/overlay/touch-control elements, and one `<script>` block (from line 422 to the end) wrapped in an IIFE with `'use strict'`.

Inside the script, the code is organized as follows. Keep new code in the same style and location.

- **Config constants** near the top: `DIFFICULTIES` (spawn rates, enemy speed, shoot chance, lives, bombs, and boss HP multiplier per `easy`/`normal`/`hard`), `KILLS_PER_STAGE`, `THEMES` (sky gradient, cloud and sun colors, and a name per stage theme), `ENEMY_TYPES`, and `BOSSES`.
- **Persistence keys**: `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, and `STORAGE_REDUCED`, all prefixed `skyfighter.`. These are the only `localStorage` usage. Reads must tolerate missing or invalid values, as the existing code does with `|| 0` and `|| 'normal'`.
- **Audio**: `ensureAudio()` creates the Web Audio context lazily on the first user gesture. `beep()` and `noiseBurst()` synthesize all sound effects. There are no audio files.
- **Canvas size**: a fixed logical size `BASE_W = 480`, `BASE_H = 720`, scaled to fit by `resize()`.
- **Input**: keyboard (`keys[e.code]`; Space fires, arrows/WASD move, `X`/Shift bomb, `P`/Escape pause), pointer and touch (`canvasPointFromEvent`), and an on-screen virtual joystick plus Fire and Bomb buttons for touch devices.
- **Game state and loop**: `resetGame()` initializes state. `update(dt)` advances the simulation, `draw()` renders a frame, and `loop(now)` calls both each `requestAnimationFrame` tick. `dt` is clamped to 0.05 s so a backgrounded tab does not cause a large jump.
- **Weapons and power-ups**: `fireWeapon()` and `applyPowerUp()`. There are three weapon levels, and bombs clear the screen and damage bosses.
- **Bosses**: `BOSS_PATTERNS` holds the bullet-pattern functions (`fireRadial`, `fireAimedSpread`, `fireCross`, `fireSpiralBurst`, and others). `updateBoss()` and `killBoss()` manage them.
- **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()`, drawn with the 2D context only.
- **DOM HUD**: hearts, bombs, score, multiplier, weapon, and boss bar are updated through DOM helpers such as `renderHearts`, `renderBombs`, `showComboPop`, and `showStageBanner`. Screen-reader announcements go through `announce()` into `#srLive`.
- **Adaptive performance**: `trackPerf(dt)` tracks frame timing and sets a `quality` level (0 full, 1 medium, 2 low) that trims effects when the frame rate drops.
- **Accessibility**: `reducedMotion` is stored per player but defaults to the OS `prefers-reduced-motion` setting. It toggles a `reduced-motion` body class. Screen shake, flashes, and similar effects should respect it.

## Conventions

- Keep the whole game in `index.html` unless the user asks for a split. Do not add frameworks, a build step, or external CDN dependencies. The page currently makes no network requests.
- Stay with vanilla JavaScript (ES2015+ syntax already in use: `const`/`let`, arrow functions, template strings). Match the existing 2-space indentation and single-quote string style.
- Put tunable numbers in the config constants rather than inlining them in the update logic.
- Preserve mobile behavior: the layout uses `viewport-fit=cover`, safe-area insets, `touch-action: none`, and the touch controls. Check phone-width layouts when changing HUD or overlay CSS.
- Do not change the `localStorage` key names without a migration plan, because they hold players' saved best score, mute, difficulty, and motion settings.

## Verifying changes

There are no automated tests. To verify a gameplay or UI change:

1. Serve the repo (or open `index.html`) and play through at least one stage and a boss fight.
2. Exercise the pause, bomb, and difficulty controls, and confirm the best score persists after a reload.
3. Check the layout at a narrow (phone) viewport as well as desktop.
4. Check the browser console for errors.

Say explicitly in your summary when you could not run the game, rather than claiming it works.

## Git workflow

- Develop on the branch specified for this session. Do not push to other branches without explicit permission.
- Write commit messages in the existing style: a short imperative summary line, followed by a body explaining what changed and why when the change is non-trivial.
- Do not open a pull request unless the user asks for one.
