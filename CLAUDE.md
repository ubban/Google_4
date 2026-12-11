# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser as a single HTML5 canvas page.

- `index.html` is the entire game: markup, CSS (inline `<style>`), and JavaScript (one inline `<script>` wrapped in an IIFE, starting around line 422).
- `README.md` is a placeholder with no project description.
- There is no build step, no package manager, no bundler, no framework, and no test suite. Do not add one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server` and visit `/index.html`).
- There are no automated tests or linters configured. Verify changes by playing the game in a browser and exercising the affected path (see "Manual checks" below).
- For a quick syntax check of the inline script without a browser, extract the `<script>` block to a scratch file and run `node --check` on it.

## Code structure (inside `index.html`)

The script is organized in sections, roughly in this order:

1. **DOM references**: `const xxxEl = document.getElementById(...)` at the top.
2. **Persistence keys**: `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (all prefixed `skyfighter.`).
3. **Tunables**: `DIFFICULTIES` (spawn rate, enemy speed and shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`.
4. **Audio**: `ensureAudio()`, `beep()`, `noiseBurst()`, and the `sfx` helpers. Audio is synthesized with the Web Audio API; there are no audio files.
5. **Input**: a `keys` map keyed by `e.code`, plus touch joystick and FIRE/BOMB buttons, and mouse steering on the canvas.
6. **Game state and loop**: `resetGame()`, `update(dt)`, and the render functions (`drawPlane`, `drawBossShip`, and so on). State variables such as `score`, `lives`, `running`, `paused`, `gameOver` are module-level `let`s inside the IIFE.
7. **Weapons and bosses**: `fireWeapon()`, `applyPowerUp()`, `useBomb()`, and the boss attack patterns in `BOSS_PATTERNS` (`fireRadial`, `fireAimedSpread`, `fireCross`, and so on).
8. **UI and overlay**: HUD updates (`renderHearts`, `renderBombs`, `showStageBanner`, `showComboPop`), the title/pause/game-over overlay, and the `togglePause()` function.

Everything is private to the IIFE. Nothing is exported and no globals are added, so keep it that way.

## Conventions

- Keep the single-file design. New code goes in `index.html`, inside the existing IIFE.
- Use `const` by default and `let` only for mutable state. Keep `'use strict'` behavior intact.
- Use the existing style: two-space indentation, single quotes in JS, and small named functions.
- Game tuning belongs in the constant tables (`DIFFICULTIES`, `THEMES`, `ENEMY_TYPES`, `BOSSES`) rather than as magic numbers in logic.
- Time-based motion uses the `dt` passed to `update(dt)`. Do not tie movement to frame count.
- Persist settings only through the existing `skyfighter.*` localStorage keys. Read them with a fallback default, as the current code does.
- Respect the reduced-motion setting (`reducedMotion`) when adding screen shake, flashes or pulses.
- Keep touch and keyboard/mouse controls working together. Any new action needs a key binding, a touch control where relevant, and a mention in `controlsHint`.
- Do not add external network requests, analytics, or third-party scripts. The game is self-contained.

## Controls (for reference when editing input)

- Move: mouse on the canvas, arrow keys or WASD, or a touch joystick (drag left side).
- Fire: Space (held), mouse button (held on canvas), or the FIRE button.
- Bomb: `X` or Shift, or the BOMB button.
- Pause: `P` or Escape, or the pause button.
- Mute and reduced motion: top-bar buttons.

## Manual checks before finishing a change

Play through the affected feature in a desktop browser and, if the change touches input, layout or the HUD, at phone width too:

- Start a run on each difficulty and confirm lives, bombs and enemy spawns behave.
- Collect power-ups and confirm weapon level changes; use a bomb and confirm it clears the screen and damages bosses.
- Reach a stage boss (after `KILLS_PER_STAGE` kills) and confirm the boss bar, patterns and stage banner.
- Pause and resume, lose all lives, and confirm the game-over stats and the best score persist after a reload.
- Check the console for errors.

## Things to avoid

- Do not introduce a build system, package.json, or a framework without an explicit request.
- Do not split the game into multiple files unless asked; the single-file layout is intentional.
- Do not commit generated or scratch files.
