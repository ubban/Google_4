# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static web project. Its only game is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser on a `<canvas>`.

Files:

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–362), and JavaScript (`<script>`, starts ~line 422). There is no build step, bundler, or package manager.
- `README.md` — a one-line title. Keep it accurate if the project's description changes.
- No tests, linter, or CI config exists yet.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`). No install step is needed.

## Code layout inside `index.html`

The script is a single IIFE with `'use strict'`. Keep new code inside it rather than leaking globals.

- **DOM refs** — `document.getElementById(...)` lookups at the top of the IIFE. Add new refs there.
- **Storage keys** — `skyfighter.*` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Reuse this prefix for any new persisted setting, and wrap `localStorage` access so it does not throw in private or blocked contexts.
- **Difficulty** — the `DIFFICULTIES` table holds per-level tuning (spawn timing, etc.). Balance changes belong there rather than in hard-coded numbers in the update loop.
- **Adaptive performance** — `trackPerf(dt)` averages the last 45 frame times and steps a `quality` level (0 full, 1 medium, 2 low). Respect `quality` when adding heavy per-frame work.
- **Audio** — Web Audio synth helpers (`ensureAudio`, `beep`, `noiseBurst`, `sfx.*`). Audio is created lazily on the first user gesture; call `ensureAudio()` from input handlers, not at load.
- **Game state** — module-level `let` variables (player, enemies, bullets, power-ups, boss, stage, score). `resetGame()` must reset any new state you add.
- **Update / draw split** — `update(dt)` advances the simulation, `draw()` renders it, and `loop(now)` drives both. Keep logic out of `draw()` and rendering out of `update()`.
- **Bosses** — `spawnBoss`, `updateBoss`, `killBoss`, and the `fire*` pattern helpers (`fireRadial`, `fireAimedSpread`, `fireSpiralBurst`, etc.). The boss for a stage is `BOSSES[(stage - 1) % BOSSES.length]`, so adding bosses changes the stage rotation.
- **Weapons** — `vulcan` and `laser`, toggled by a power-up. `fireWeapon()` is the entry point.

## Controls (keep in sync with the HUD and help text)

- Move: arrow keys or WASD; touch uses the on-screen joystick; mouse moves the ship on the canvas.
- Fire: Space (hold), or the fire button / mouse button.
- Bomb: X or Shift, or the bomb button.
- Pause: P or Escape.
- Mute and reduced-motion toggles are in the HUD.

If you change a binding, update the handler in the `keydown`/`keyup` block and any on-screen hint text together.

## Accessibility and mobile

- Respect `prefers-reduced-motion`. The `reducedMotion` flag (seeded from the media query, overridable in the HUD) scales down screen shake and flash. Route new shake/flash effects through `screenShake()` or check `reducedMotion`.
- Screen-reader announcements go through `announce()` into the `#srLive` live region. Use it for important state changes (stage start, game over).
- The layout must work at phone width with no horizontal scroll. Test touch controls with `touchstart`/`touchend`, and call `preventDefault` where the existing handlers do.
- Keep the `viewport` meta tag as is; it disables user zoom for the game.

## Conventions

- Plain HTML, CSS, and vanilla JS only. Do not add frameworks or dependencies without a clear reason.
- Match the existing style: 2-space indentation, single quotes in JS, `const` by default, arrow functions for callbacks.
- Keep the game in one file unless it grows enough to justify splitting it. If you split it, update this document.
- Comment only where the reasoning is not obvious from the code (for example, a non-obvious tuning constant).

## Verifying changes

There is no automated test suite. After a change:

1. Load `index.html` in a browser and check the console for errors.
2. Play through at least one stage and one boss on each difficulty you touched.
3. Check pause, mute, reduced-motion, and game-over/restart.
4. For UI or layout changes, check the page at a phone-sized viewport as well as desktop.

If you add a test harness or tooling later, document the command here.

## Git

- Development branch for this work: `claude/gifted-tesla-juawkw`. Commit and push there; do not push to other branches without explicit permission.
- Write short, imperative commit messages that describe the change (e.g. "Add homing shot to boss pattern").
- Do not open a pull request unless asked.
