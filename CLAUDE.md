# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

Google_4 is a single-page browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. The entire game lives in one file, `index.html`. `README.md` is a placeholder.

There is no build step, no package manager, no dependencies, and no test suite. To run the game, open `index.html` in a browser (or serve the directory with any static server).

## Layout of `index.html`

The file has three parts, in order:

1. **`<head>`**: meta tags (viewport, theme color), an inline SVG favicon, and the `<title>`.
2. **`<style>`**: all CSS, including HUD, overlay, touch controls, vignette/flash effects, and the `heartBeat` keyframes. Dark color scheme (`color-scheme: dark`).
3. **Markup**: the canvas (`#gameCanvas`), the HUD (`#hud` with score, best, multiplier, weapon, hearts, bombs), the boss bar, touch controls (`#moveZone`, `#fireBtn`, `#bombBtn`), and the start/game-over overlay (`#overlay`).
4. **One `<script>`** containing a single IIFE. Everything below lives inside it.

Within the script, the main pieces are:

- **DOM references**: grabbed once at the top, named after their element IDs.
- **Persistence**: `localStorage` keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Read at startup, written on change.
- **Config tables**: `DIFFICULTIES` (easy / normal / hard: spawn rates, enemy speed, shoot chance, starting lives and bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes, cycled by stage), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six bosses, each with its own colors and HP multiplier).
- **Audio**: Web Audio API only, lazily created by `ensureAudio()`. Sound effects are built from `beep()` and `noiseBurst()` and grouped in `sfx`. No audio files.
- **Input**: keyboard (`keys` map; arrows/WASD move, Space fires, X or Shift bombs, P or Esc pauses), mouse on the canvas, and touch (virtual joystick plus on-screen buttons). Touch detection uses `isTouchDevice`.
- **Game state**: module-level `let`s (`player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, `boss`, `score`, `lives`, `stage`, `chain`, `multiplier`, and so on). `resetGame()` reinitializes them.
- **Loop**: `update(dt)` advances the simulation, `draw()` renders, and `loop(now)` drives both via `requestAnimationFrame`. `dt` is clamped to 50 ms. `trackPerf()` adapts a `quality` level (0 full, 1 medium, 2 low) when frame times slip.
- **Layout scaling**: the canvas is logically `BASE_W × BASE_H` (480 × 720) and `resize()` scales it to fit the window, capped at 1.6×.

## Working conventions

- **Keep it one file.** Do not split `index.html` into modules, add a bundler, or add dependencies unless the user asks. Everything should keep working by opening the file directly.
- **No external resources.** The page loads nothing from the network. Keep it that way: no CDN scripts, fonts, or images. Use canvas drawing, CSS, and Web Audio.
- **Match the existing style.** Two-space indentation inside the script and style blocks, `const` by default, arrow functions for callbacks, and config values kept in the tables at the top of the script rather than hard-coded in logic.
- **Respect reduced motion.** Effects that shake, flash, or pulse should check the `reducedMotion` flag, which is seeded from the `prefers-reduced-motion` media query and can be toggled by the player.
- **Keep both input paths working.** Any new control must work with keyboard, mouse, and touch. Touch targets should stay usable on a phone-sized viewport.
- **Mind the frame budget.** The loop runs every frame. Avoid allocating large objects or arrays per frame in `update` or `draw`, and respect the `quality` level when adding expensive effects.
- **Balance changes go in the tables.** Tuning for difficulty, enemies, bosses, and themes belongs in `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, and `THEMES`.

## Verification

There are no automated tests or linters. To check a change:

1. Open `index.html` in a desktop browser and play through at least one stage, including a boss fight if the change touches combat, bosses, or stage progression.
2. Check each difficulty if the change affects balance.
3. For UI or layout changes, check a narrow (phone-width) viewport as well as a desktop one.
4. Check the browser console for errors.

If you cannot run a browser in the environment, say so explicitly and verify by reading the code instead.

## Git

- Develop on the branch `claude/gifted-tesla-7vbbys`. Push to that branch only, unless the user says otherwise.
- Do not open a pull request unless the user explicitly asks for one.
- Commit only when asked.
