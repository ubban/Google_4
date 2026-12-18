# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

A single-file browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up on an HTML5 canvas.

- `index.html` is the entire app: inline `<style>`, markup, and one inline `<script>` IIFE. There is no build step, no bundler, no package.json, and no dependencies.
- `README.md` is a placeholder and carries no project documentation.
- Git history: `4efdad1` (initial commit) and `c4dc8f6` (the Sky Fighter game).

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`). Nothing needs to be installed.

## Code layout inside `index.html`

- **`<style>`**: HUD pills, overlay card, top bar, touch controls, and `body.reduced-motion` overrides that disable animations.
- **`<body>`**: `#hud` (score, best, multiplier, weapon, hearts, bombs), `#bossBarWrap`, `#comboPop`, `#stageBanner`, `#topBar` (mute, reduced-motion, pause), `#srLive` (aria-live region), `#touchControls`, and `#overlay` (title card, difficulty buttons, start button, controls hint).
- **`<script>`** (one IIFE, `'use strict'`), roughly in this order:
  1. DOM lookups and `STORAGE_*` keys.
  2. Persistence and preferences: best score, mute, difficulty, reduced motion. Reduced motion defaults to the OS `prefers-reduced-motion` setting.
  3. `trackPerf` adaptive quality: steps `quality` 0–2 based on a rolling frame-time average, trimming particles and shadow glow.
  4. Config tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (background palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six designs that cycle by stage).
  5. Audio: a lazily created `AudioContext` (`ensureAudio`), a master gain into a compressor, and the `sfx` table built from `beep` and `noiseBurst`. Stereo pan follows on-screen x.
  6. HUD rendering helpers, screen shake, flash, and combo/stage banners.
  7. Input: keyboard, mouse steering and fire (canvas), touch joystick, and FIRE/BOMB buttons. Keyboard and touch take priority over mouse steering.
  8. Game state: `resetGame`, `update(dt)`, `fireWeapon`, `useBomb`, `applyPowerUp`, spawning, collisions, and combo/score logic.
  9. Boss attack patterns: `BOSS_PATTERNS` plus `fire*` helpers, driven by `updateBoss`. Each attack has a telegraph before it fires.
  10. `loseLife`, `killBoss`, `endGame`, `togglePause`.
  11. Rendering: `drawPlane`, `drawBossShip`, `drawClouds`, `draw()`.
  12. `loop(now)` game loop and the start-button handler.

Gameplay tuning lives in the config tables near the top of the script. Start there before changing numbers in logic code.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not introduce a build tool, framework, or external CDN dependency without asking.
- Keep the code style already in use: `const`/`let`, arrow callbacks, two-space indentation, and single quotes in JS.
- Persisted state uses the `skyfighter.*` localStorage keys. Add new keys under the same prefix and declare them with the other `STORAGE_*` constants. Storage access can throw in private windows, so wrap new access in try/catch if you add it.
- Any new visual motion must respect `reducedMotion`: either skip it in code or add a matching `body.reduced-motion` rule in the stylesheet.
- New sound effects go through the `sfx` table and the existing synth helpers rather than creating ad-hoc oscillators.
- Preserve the `aria-live` announcements for life loss, boss defeat, and game over when you change those flows.
- Keep the layout working at phone width (the viewport meta disables zoom; the HUD wraps and the touch controls are shown on touch devices).

## Verifying changes

There is no test suite or linter. Verify by running the game:

- Load `index.html` in a browser and check the browser console for errors.
- For gameplay changes, the previous commits were checked with a headless Playwright script (`require('playwright')`, `chromium.launch()`). Exercise the paths you changed: firing, collisions, pickups, boss spawn and death, stage advance, each difficulty, mute, reduced motion, bomb, and pause.
- Check the start overlay, HUD, and touch controls at a narrow (phone-sized) viewport as well as desktop.

## Git

- Development happens on the branch named in the session instructions. Commit only there and push with `git push -u origin <branch>`.
- Do not open a pull request unless the user asks for one.
