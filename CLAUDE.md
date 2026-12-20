# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. The entire game (HTML, CSS, and JavaScript) lives in a single file, `index.html`. `README.md` is a placeholder and has no project documentation.

There is no package manager, build step, bundler, linter, or test suite. There is no `package.json`, and there is no `.github/` directory.

## Running and verifying changes

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- No install or compile step is needed.
- Because there are no automated tests, verify gameplay changes by playing in a browser. Check the desktop controls and, when touch code changes, the touch controls too. The Playwright install that the environment provides can be used for scripted checks.

## Code layout (`index.html`)

- **Lines ~1–361**: `<style>` block. Layout, HUD, overlays, and touch control styling. The HUD uses a `.stat` class with a `.label` and a `.val`.
- **Lines ~363–420**: markup. A single `<canvas id="gameCanvas">` plus the HUD, overlays, and touch controls.
- **Lines ~422 onward**: one inline `<script>`, wrapped in an IIFE-style scope. It holds:
  - DOM references (`const ...El = document.getElementById(...)`).
  - Tuning tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`.
  - Persistence keys and reads.
  - Audio (Web Audio API, lazily created by `ensureAudio()`).
  - Input handling (keyboard, mouse, touch joystick, and fire/bomb buttons).
  - The game loop, entity spawning and update, drawing (`drawPlane`, `drawBossShip`, and others), collisions, power-ups, bombs, and stage progression.

Keep the game as a single self-contained file unless the user asks for a restructure. Do not add dependencies, a bundler, or external assets without asking.

## Game mechanics to preserve

- **Difficulty** (`DIFFICULTIES`): `easy`, `normal` (default), `hard`. Each sets spawn timing, enemy speed, enemy fire chance, starting lives, starting bombs, and a boss HP multiplier.
- **Stages**: a stage ends after `KILLS_PER_STAGE` (18) kills, which triggers a boss fight. Stage number selects a background theme from `THEMES`, cycling through the list.
- **Enemies** (`ENEMY_TYPES`): `grunt` (stage 1+), `interceptor` (stage 1+, weaving), and `tank` (stage 2+, 4 HP). Each enemy type has a `minStage` gate.
- **Bosses** (`BOSSES`): six bosses, each with its own palette and `hpMul`.
- **Weapons**: `vulcan` (default) and `laser`. A weapon power-up toggles between them. Fire rate differs by weapon.
- **Smart bombs**: limited per run, set by difficulty.
- **Scoring**: a combo chain multiplier (`chain`, `multEl`) and a per-run best score stored locally.

## Controls

| Action | Keyboard | Touch / mouse |
|---|---|---|
| Move | Arrow keys or WASD | Left-side joystick, or mouse move over the canvas |
| Fire | Space (hold) | Fire button (hold), or mouse down |
| Smart bomb | X or Shift | Bomb button |
| Pause | P or Escape | Pause button |

## Persistence

`localStorage` keys, all prefixed `skyfighter.`:

- `skyfighter.bestScore`
- `skyfighter.muted`
- `skyfighter.difficulty`
- `skyfighter.reducedMotion`

Reads and writes should stay defensive. Storage can be unavailable (for example in private browsing), so wrap access so the game still runs without it. Keep these key names stable, because changing them resets players' saved best scores and settings.

## Conventions

- Keep changes small and in the existing style: plain ES2015+ JavaScript, no frameworks, `const` and `let`, and camelCase names.
- Put new tuning numbers in the existing tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding them in the update loop.
- Respect reduced motion. The `reducedMotion` flag and the motion toggle control screen shake and flash effects, so new visual effects should honor it.
- Keep the layout working at phone width. The game scales its canvas to fit the viewport (`resize`), and touch controls appear on touch devices (`isTouchDevice`).
- Keep the accessibility hooks in place: the `srLive` live region is used by `announce()` for screen-reader updates.
- Do not commit generated or temporary files.

## Git

- Development branch for this work: `claude/gifted-tesla-o1oi8j`.
- Commit messages should be short and describe the gameplay or code change.
