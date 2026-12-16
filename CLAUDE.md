# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser as a single-page HTML5 canvas app.

- `index.html` — the entire game: inline `<style>`, the HTML/HUD/overlay markup, and one inline `<script>` IIFE (~1,670 lines). There is no build step, bundler, package manager, or test suite.
- `README.md` — placeholder; no real project docs yet.

To run the game, open `index.html` in a browser (or serve the directory with any static server). No install step is needed.

## Repository layout and conventions

- Keep the game self-contained in `index.html` unless there is a clear reason to split it. If you split files, update every reference and note it here.
- No external assets: graphics are drawn with the 2D canvas API and audio is synthesized with the Web Audio API. Do not add image, audio, or font files or CDN dependencies without asking.
- Store user preferences only under the existing `skyfighter.*` localStorage keys (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`). The current code reads and writes these without try/catch; any new storage access should wrap it, since localStorage can throw in private windows or when storage is blocked.
- Match the existing code style: 2-space indentation, single quotes in JS, `'use strict'` inside the IIFE, and `const`/`let` only.

## Code structure inside `index.html`

The script is organized roughly as:

1. **DOM lookups** — cached `getElementById` references at the top of the IIFE.
2. **Tuning tables** — `DIFFICULTIES` (spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky/cloud/sun palettes), `ENEMY_TYPES`, and `BOSSES`. Balance changes should usually go here.
3. **Audio** — `ensureAudio`, `beep`, `noiseBurst`, and the SFX helpers. Audio starts only after a user gesture.
4. **Input** — keyboard (`keydown`/`keyup` populate a `keys` map by `e.code`), mouse/pointer steering, and a touch joystick plus FIRE and BOMB buttons shown when a touch device is detected.
5. **Game state and logic** — `resetGame`, `update(dt)`, weapon firing (`fireWeapon`), power-ups (`applyPowerUp`), enemies and bosses (`spawnEnemy`, `spawnBoss`, `BOSS_PATTERNS`, `updateBoss`, `killBoss`), bombs (`useBomb`), lives (`loseLife`), and `endGame`.
6. **Rendering** — `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`, and particle/explosion helpers.
7. **Main loop** — `loop(now)` uses `requestAnimationFrame`, clamps `dt` to 0.05 s, and calls `trackPerf`, `update`, and `draw` only while running and not paused.

Game logic is frame-rate independent through `dt`. Keep new timed behavior based on `dt`, not frame counts.

## Controls (keep the in-game hint in sync)

- Keyboard: Arrows/WASD move, Space fire, X or Shift bomb, P or Esc pause.
- Mouse: move to steer, click to fire.
- Touch: drag left zone to fly, tap FIRE, tap BOMB.

If you change a control, update both the key handlers and the `#controlsHint` text in the markup.

## Accessibility and UI

- Reduced motion is applied by toggling `body.reduced-motion` (CSS rules disable vignette pulse, hit/bomb flashes, banners, and similar effects). It defaults to the `prefers-reduced-motion` media query and can be overridden with the 🎆 button, persisted in `skyfighter.reducedMotion`. New shake, flash, or large animations should respect it, and screen shake should check it in JS.
- Announcements for screen readers go through the `#srLive` live region via `announce()`.
- The layout must work on phones: `viewport-fit=cover`, safe-area insets, and `touch-action: none` on the canvas and controls. Do not allow page scrolling.

## Working on this repo

- There are no automated tests or linters. Verify changes by loading `index.html` in a browser and playing through the affected path (menu, a stage, a boss, game over), and check the browser console for errors.
- When changing game balance, check all three difficulty levels.
- Git: develop on the branch assigned for the session. Do not push to `main` or other branches without explicit permission. Do not open pull requests unless asked.
- Keep commits focused. Describe gameplay changes in the commit message in terms of player-visible behavior.
