# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in a 2D HTML5 canvas.

- `index.html` (~1,670 lines): the entire game. Inline CSS in `<style>`, markup, and one IIFE in a single `<script>` block. There are no external dependencies, no bundler, and no build step.
- `README.md`: a one-line placeholder.

There is no package manager, test suite, linter, or CI config in the repo.

## Running the game

- Open `index.html` directly in a browser, or serve the folder with any static server (for example `python3 -m http.server`).
- Requires a modern browser with Canvas 2D, Web Audio, and `localStorage`.

## Code layout inside `index.html`

The script is one IIFE. Rough order of sections:

1. **DOM lookups and constants**: element refs, `STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE` (18), `THEMES` (6 stage backdrops), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (6 bosses).
2. **Persistence and settings**: best score, mute, difficulty, and reduced-motion, all stored in `localStorage` under `skyfighter.*` keys.
3. **Audio**: lazily created `AudioContext`, with `beep`, `noiseBurst`, and a `sfx` table. Sounds are synthesized, with no audio files.
4. **HUD and effects**: hearts, bombs, combo popups, stage banner, screen shake, hit flash.
5. **Layout**: fixed logical canvas of 480×720, scaled to fit the window (max 1.6×) in `resize()`.
6. **Input**: keyboard (`keys[e.code]`), mouse steering and click-to-fire, and touch joystick plus FIRE and BOMB buttons.
7. **Game state and logic**: `resetGame()`, `spawnEnemy()`, `spawnBoss()`, `fireWeapon()`, `useBomb()`, `update(dt)`, `updateBoss(dt)`.
8. **Rendering**: `draw()`, `drawPlane()`, `drawBossShip()`, `drawClouds()`.
9. **Main loop**: `loop(now)` clamps `dt` to 50 ms, calls `trackPerf` for adaptive quality, then `update` and `draw`. The loop only updates while `running && !paused`.

Keep new code in the same IIFE and follow the existing naming and section comments. Do not introduce a build step or external libraries unless the user asks for one.

## Gameplay reference (for changes to balance or content)

- **Difficulty** (`DIFFICULTIES`): Easy, Normal (default), and Hard. Each sets spawn timing, enemy shoot chance, starting lives, starting bombs, and boss HP multiplier.
- **Weapons**: Vulcan (spread up to 3 shots) and Laser (up to 3 lanes, pierce 2 at level 3). Power-ups raise weapon level.
- **Power-ups**: `life`, `bomb`, and `weapon` (`powerUps` array, spawned around line 1060).
- **Stages**: `KILLS_PER_STAGE` kills per stage. Each stage advances the theme. Once `stageKills` reaches `KILLS_PER_STAGE`, a boss is spawned about 1.2 s later (`spawnBoss`).
- **Scoring**: kill-chain multiplier (`chain`, `chainTimer`, `multiplier`). Best score persists in `localStorage`.

## Conventions

- **Accessibility**: keep the `prefers-reduced-motion` path working. Screen shake, flashes, and pulses must respect `reducedMotion`. Keep the `#srLive` live region updated for important state changes.
- **Mobile**: the page uses `touch-action: none` and `user-select: none`. Any new control must work with touch. HUD and top-bar positioning use `env(safe-area-inset-*)` so notches are respected; keep that pattern for new fixed-position UI.
- **Storage**: wrap new `localStorage` access in try/catch if it can run in private or restricted contexts. Existing calls do not, so match the surrounding style unless you are changing that code.
- **Styling**: colors and sizes are set inline in `<style>`. Keep the existing palette (navy and blue sky, yellow score accent, green weapon, orange multiplier).

## Verifying changes

There are no automated tests. For any gameplay or UI change:

1. Open the page in a browser (or use the `run` skill, or Playwright with the pre-installed Chromium).
2. Check the start overlay, each difficulty, a full stage loop into a boss, pause/resume, game over, and best-score persistence after reload.
3. Check the mobile layout at phone width for HUD overlap and touch controls.
4. Check the browser console for errors.

Say clearly in the final report which of these checks were run and which were not.

## Git workflow

- Develop on `claude/gifted-tesla-l90pgc` unless told otherwise. Push with `git push -u origin <branch>`.
- Do not open a pull request unless the user explicitly asks for one.
- Keep commit messages descriptive, in the same style as the existing history (a short imperative subject, then a body of bullet points for larger changes).
