# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser.

- `index.html` — the entire game: HTML, CSS (inline `<style>`), and JavaScript (inline `<script>`) in one file (~1,670 lines).
- `README.md` — a placeholder title only.

There is no build step, bundler, package manager, test suite, or linter. Do not add one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser: check the affected behavior on desktop (keyboard/mouse) and, for input or layout changes, in a mobile-sized viewport with touch emulation.
- For a quick syntax check of the inline script, extract it and run `node --check` on the extracted file (write it to a scratch location, not the repo).

## Architecture notes

The game is one `'use strict'` IIFE in the inline script, with these main parts, in roughly file order:

- **DOM refs and storage keys** (~L426–466): all `getElementById` lookups. Persistent settings use `localStorage` under the `skyfighter.*` prefix: `bestScore`, `muted`, `difficulty`, `reducedMotion`. Every storage access should stay wrapped so the game still works if storage is unavailable.
- **Tunables** (~L485–516): `DIFFICULTIES` (easy/normal/hard: spawn rates, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled by stage). Prefer changing balance here rather than in the update loop.
- **Audio** (~L543–680): Web Audio API synthesis (`beep`, `noiseBurst`, `sfx`). No audio asset files. Audio is created lazily via `ensureAudio()` on the first user gesture, which browsers require.
- **Effects and HUD** (~L680–750): hearts/bombs rendering, screen shake, flash, combo and stage banners.
- **Layout** (~L753): the canvas uses a fixed logical size `BASE_W × BASE_H` (480 × 720) and is scaled by `resize()`, capped at 1.6×.
- **Input** (~L768–870): keyboard (`keys` map keyed by `e.code`), touch joystick plus FIRE/BOMB buttons, and mouse (move to steer, click to fire). Touch and mouse paths are separate; keep both working when changing controls.
- **Game loop**: update-then-draw per frame. `trackPerf()` monitors frame times and steps the `quality` level (0 full, 1 medium, 2 low) down when frames run slow.

Keyboard controls: Arrows/WASD move, Space fire, X or Shift bomb, P or Esc pause. The in-page hint text (`#controlsHint`) must be updated if controls change.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Don't introduce a framework or external dependencies; the page currently loads no external scripts or stylesheets.
- Match the existing style: 2-space indentation, single quotes in JS, `const` by default, constants in `UPPER_SNAKE_CASE`.
- Keep the page usable at phone width (the viewport meta disables zoom and the layout uses `vw`/`clamp()`); don't add horizontal scrolling.
- Respect the reduced-motion setting: effects that shake or flash should honor `reducedMotion`.
- Keep the accessibility hooks in place (`srLive` live region via `announce()`), and keep text readable in the dark theme (`color-scheme: dark`).

## Git

- Development branch: `claude/gifted-tesla-n3qdqm`. Push there with `git push -u origin <branch>`.
- Don't create pull requests unless explicitly asked.
- Don't commit secrets or local editor/OS files.
