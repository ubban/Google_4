# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a single-file HTML5 canvas vertical shoot-em-up (Raiden-style). There is no build system, package manager, or test suite.

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–360), body/HUD/overlay markup (~361–420), and one inline `<script>` IIFE (~422–end) containing all game logic.
- `README.md` — minimal placeholder.
- Target: a 480×720 logical canvas, scaled to fit the window (max 1.6× scale), with mobile touch controls.

## Running and verifying

- Open `index.html` directly in a browser. No server or install step is needed.
- There are no automated tests or linters configured. Verify changes by playing the game in a browser (desktop keyboard/mouse and, if relevant, touch emulation) and checking the affected behavior.
- Keep the file self-contained: no external scripts or stylesheets, and no network dependencies.

## Code layout inside the script

All game code lives in one IIFE with `'use strict'`. Key sections, in source order:

1. **DOM references** — `getElementById` lookups for HUD, overlay, touch controls, and boss bar.
2. **Storage keys** — `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` (all in `localStorage`).
3. **Config constants** — `DIFFICULTIES` (spawn rate, enemy speed/fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (per-stage sky palettes, cycled by stage), `ENEMY_TYPES` (grunt, interceptor, tank with `minStage` gating), `BOSSES` (six bosses with HP multipliers).
4. **Adaptive quality** — `trackPerf` drops visual quality (0 full → 2 low) when average frame time is poor.
5. **Audio** — lazily created via `ensureAudio()`; `beep`/`noiseBurst` helpers; respects the mute setting.
6. **HUD helpers** — hearts, bombs, combo pop, stage banner, screen shake, flash.
7. **Input** — `keys` map for keyboard, joystick and fire/bomb buttons for touch, mouse steering/fire on the canvas. Input handlers call `ensureAudio()` to satisfy autoplay policies.
8. **Game state and loop** — `resetGame`, `update(dt)`, `draw()`, `loop(now)`. Weapons (`fireWeapon`, power-up levels), bombs (`useBomb`), enemy spawning, bosses (`BOSS_PATTERNS`, `updateBoss`, `killBoss`), lives (`loseLife`), and `endGame`/`togglePause`.

## Controls (keep the in-game hint in sync)

The hint text lives in `#controlsHint` (~line 417). If you change controls, update it.

- Keyboard: Arrows/WASD move, Space fire, X or Shift bomb, P or Esc pause.
- Mouse: move to steer, click to fire.
- Touch: drag left zone to fly, FIRE and BOMB buttons.

## Conventions

- **Single file.** Add new CSS, markup, and JS to `index.html` rather than creating separate assets, unless the user asks for a restructure.
- **Plain JS and CSS.** No frameworks or build steps.
- **Tune through constants.** Difficulty, stage pacing, enemy stats, and boss HP live in the config objects near the top of the script. Prefer editing those over hard-coding numbers in logic.
- **Respect reduced motion.** Visual effects such as screen shake and pulses are gated by `reducedMotion` / the `reduced-motion` body class. New animations should honor it.
- **Accessibility.** Announcements go through `announce()` into the `srLive` live region. Keep buttons labeled and keyboard-reachable.
- **Persist via the existing keys** under the `skyfighter.` prefix, and wrap storage access in a way that still works if `localStorage` is unavailable.
- **Keep the mobile layout working.** Canvas scaling uses `resize()`; check changes at phone-sized viewports.

## Git

- Development branch: `claude/gifted-tesla-c0w9sa`. Commit and push there, not to other branches without permission.
- Do not open pull requests unless explicitly asked.
