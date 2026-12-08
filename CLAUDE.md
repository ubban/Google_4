# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single-page HTML5 canvas game.

- `index.html` is the entire game: markup, CSS, and JavaScript in one file (~58 KB).
- `README.md` is a placeholder with no project documentation yet.

There is no build step, package manager, bundler, test suite, or linter. Do not add one unless asked.

## Running the game

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- Desktop controls: mouse to steer and click to fire, or arrow keys / WASD to move, Space to fire, X or Shift to use a smart bomb, P or Escape to pause.
- Touch controls: a virtual joystick on the left, with fire and bomb buttons.

## Code architecture

All game logic lives in one IIFE inside the `<script>` tag at the bottom of `index.html`. Keep it that way unless the user asks for a split.

Key sections, roughly in file order:

- **Config constants** (near the top of the script): `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, and `BOSSES`. Tune gameplay here before changing logic.
- **Storage keys**: `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, and `STORAGE_REDUCED`, all prefixed `skyfighter.`. Changing a key resets that user's saved value.
- **Audio**: a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`). Audio is created lazily on the first user gesture.
- **Input**: `keys` map for keyboard, joystick and button handlers for touch, and mouse handlers on the canvas.
- **Game state and loop**: `resetGame`, `update(dt)`, `draw()`, and `loop(now)`. `dt` is clamped to 0.05 s. Update and draw run only when `running && !paused`.
- **Weapons and bosses**: `fireWeapon`, `applyPowerUp`, the `fire*` pattern helpers, and `BOSS_PATTERNS`, which `updateBoss` drives.
- **Rendering**: `drawPlane`, `drawBossShip`, `drawClouds` (parallax), and `draw()`. All drawing uses the 2D canvas context on a fixed `BASE_W × BASE_H` (480 × 720) logical size, scaled by `resize()`.
- **HUD and overlays**: the DOM elements in the markup (score, hearts, bombs, boss bar, overlay card). The canvas does not draw the HUD.

## Conventions

- Vanilla JavaScript, HTML, and CSS only. No frameworks, no CDN dependencies, no network requests.
- Keep the file self-contained so it works opened from disk.
- Use `const` and `let`, keep `'use strict'`, and follow the existing 2-space indentation.
- Keep gameplay numbers in the config constants rather than hard-coding them in functions.
- Preserve accessibility hooks when editing UI: `srLive` announcements through `announce()`, the reduced-motion toggle, and the `prefers-reduced-motion` default.
- Preserve mobile support: `touch-action: none`, safe-area insets, and the touch control elements.
- Wrap `localStorage` access in a way that still works if storage is unavailable (private windows, blocked site data).

## Verification

There are no automated tests. After changing gameplay or UI:

1. Load `index.html` in a browser and check the browser console for errors.
2. Play through at least one stage transition and one boss fight if the change touches combat, waves, or bosses.
3. Check both keyboard and touch layouts if the change touches controls or layout.
4. For visual changes, take a screenshot at a phone-sized and a desktop-sized viewport.

## Git and branches

- Default development branch for automated work: `claude/gifted-tesla-iobj6d`. Push there unless the user says otherwise.
- Write concise commit messages that describe the behavior change, not the file edit.
- Do not open pull requests unless the user asks for one.
