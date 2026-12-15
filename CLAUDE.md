# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, static web project. Its only real content is **Sky Fighter**, a single-page HTML5 canvas vertical shoot-'em-up in the style of Raiden: weapon switching, smart bombs, stage-based waves, and multi-pattern bosses.

## Repository layout

- `index.html` — the entire game: inline CSS (`<style>`), markup (HUD, overlays, touch controls), and one inline `<script>` IIFE with all game logic. About 1,700 lines.
- `README.md` — minimal project readme.
- `CLAUDE.md` — this file.

There is no build step, no bundler, no `package.json`, no dependencies, and no test suite. Do not add tooling (npm, bundlers, frameworks) unless the user asks for it.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by loading the game in a browser and playing through the affected path. In a sandboxed environment, a headless Chromium with Playwright works well for this.
- When changing game logic, check at least: start, shooting, bombs, power-ups, taking damage, boss fights, game over, and restart.

## Code conventions

- Keep the game as a single self-contained `index.html` unless the user asks for a split. Do not introduce external CDN scripts or fonts.
- All game code lives inside the IIFE with `'use strict'`. Do not add globals.
- Game tuning lives in top-level constant tables near the start of the script: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, and `BOSS_PATTERNS`. Prefer editing these tables over hard-coding numbers in logic.
- Canvas is sized from a base resolution of `BASE_W = 480`, `BASE_H = 720` in `resize()`. Keep coordinates in base-resolution units.
- Persistence uses `localStorage` under the `skyfighter.*` keys (`STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`). Any read or write must tolerate storage being unavailable. Keep keys stable so players' saved data survives.
- Audio is generated with the Web Audio API (`beep`, `noiseBurst`). Audio starts only after a user gesture via `ensureAudio()`. Respect the mute setting.
- Accessibility and input: keyboard (arrows/WASD style movement, Space to fire, X or Shift for bomb, P or Escape to pause), mouse, and touch (joystick, fire and bomb buttons). Keep all three working. Honor the reduced-motion setting for screen shake and similar effects, and keep the `srLive` announcements for important events.
- Match the existing style: 2-space indentation, single quotes in JavaScript, `const`/`let`, and small named functions.

## Git workflow

- Develop on the branch assigned for this session (currently `claude/gifted-tesla-gec5be`). Do not push to other branches without explicit permission.
- Write commit messages in the imperative mood with a short summary line, followed by a body that explains the why when it isn't obvious.
- Do not open a pull request unless the user asks for one.
- Do not commit secrets or local environment files.
