# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas game.

- `index.html` — the whole game: markup, CSS (`<style>`, lines 10–359), canvas
  container/HUD/overlay markup (roughly lines 361–421), and one inline IIFE `<script>`
  (roughly lines 422–1668) that holds all game logic.
- `README.md` — a one-line title. Keep it short.

There is no build step, no package manager, no bundler, and no test suite. The app is
opened directly in a browser (or served as a static file).

## Running and verifying

- Open `index.html` in a browser, or serve the directory with any static server, e.g.
  `python3 -m http.server` from the repo root, then visit `http://localhost:8000`.
- There are no automated tests or linters configured. Verify changes by playing the game
  in a browser: start a run, check the HUD, pause/resume, bomb, weapon power-ups, a boss
  fight, game over, and the mobile touch controls (use a narrow or touch-emulated viewport).
- Keep the game working as a single file. Do not split it into modules or add a build
  step unless the user asks for that.

## Code structure (inside `index.html`)

The inline script is one IIFE with `'use strict'`. Its sections, in order:

1. **DOM references** — `document.getElementById(...)` lookups for every HUD, overlay,
   and touch-control element. If you add or rename an element id, update both the markup
   and these lookups.
2. **Storage keys** — `skyfighter.bestScore`, `skyfighter.muted`,
   `skyfighter.difficulty`, `skyfighter.reducedMotion`. Changing a key orphans players'
   saved data, so only change one on purpose.
3. **Accessibility and perf helpers** — `announce()` writes to the polite live region;
   `trackPerf()` adjusts a `quality` level (0 full, 1 medium, 2 low) from frame times.
4. **Tuning tables** — `DIFFICULTIES` (spawn rate, enemy speed, shoot chance, lives,
   bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes),
   `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six boss designs with HP
   multipliers). Balance changes usually belong here, not in the logic.
5. **Audio** — a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, the `sfx` table).
   Audio starts only after a user gesture, so call `ensureAudio()` from input handlers.
6. **Input** — keyboard (`keys`), mouse on the canvas, and touch joystick plus FIRE/BOMB
   buttons. Keep keyboard, mouse, and touch paths in step when you change controls.
7. **Game state and logic** — `resetGame`, `update(dt)`, spawning
   (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), scoring (`addScore`, `breakChain`),
   weapons (`fireWeapon`, weapon levels), bombs (`useBomb`), power-ups (`applyPowerUp`),
   boss attacks (`BOSS_PATTERNS` and the `fire*` helpers, driven by `updateBoss`), and
   life/game-over flow (`loseLife`, `endGame`, `togglePause`).
8. **Rendering** — `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`, explosions and
   particles. Rendering reads game state and does not mutate it.
9. **Main loop** — `loop(now)` clamps `dt` to 0.05 s, runs `update` and `draw` only when
   the game is running and not paused, then calls `requestAnimationFrame`.

Keep `update` and `draw` separate. Do not put state changes inside drawing code.

## Conventions

- Plain JavaScript (ES2015+ features: arrow functions, `const`/`let`, template literals).
  No frameworks, no dependencies, no CDN scripts.
- Use 2-space indentation, single quotes in JS, and semicolons, matching the existing code.
- Keep the file self-contained. Inline all CSS and JS. The only external resource is the
  inline SVG favicon.
- Keep the game playable on phones: preserve the touch controls, the `viewport` meta
  settings, and the responsive `resize()` logic that scales the `480×720` base canvas.
- Respect the reduced-motion option. Screen shake, hit flash, and vignette pulse should
  stay gated by `reducedMotion` / the `reduced-motion` body class.
- Keep `aria-live` announcements and `aria-label`/`title` attributes on controls when you
  add UI.
- Do not add analytics, network calls, or external assets without the user asking.

## Git workflow

- Develop on the branch named in the session instructions (currently
  `claude/gifted-tesla-iu8yn2`). Do not push to `main` without explicit permission.
- Write commit messages in the imperative mood, with a short summary line and a body
  that explains the gameplay or code change when it is not obvious from the diff.
- Commit only when asked, or when the session instructions say to finish and push.
- Do not open a pull request unless the user asks for one.

## Notes for future changes

- Before editing `index.html`, read the section you will touch. The file is large
  (about 1,670 lines), so use offsets rather than reading it whole when possible.
- When you change tuning constants, note the old and new values in the commit message so
  the balance change can be reviewed.
- If you add a second page or a build step later, update this file to describe it.
