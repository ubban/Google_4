# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small, single-page HTML5 canvas game called **Sky Fighter**, a Raiden-style vertical shoot-'em-up. The whole game lives in one file, `index.html`: inline CSS in a `<style>` block, markup, and one inline `<script>` IIFE. There is no framework, bundler, package manager, or test suite.

Files:

- `index.html` — the entire game (about 1,670 lines).
- `README.md` — a placeholder title only.
- `CLAUDE.md` — this file.

## Running and verifying

- No build step and no dependencies. Open `index.html` directly in a browser, or serve the folder with any static server.
- There are no automated tests or linters configured. Verify changes by loading the page and playing: start a run, check the affected behavior, and watch the browser console for errors.
- For a headless check, Playwright and Chromium are preinstalled in the cloud environment. Use `chromium.launch()` without installing anything new.

## Code layout inside `index.html`

The script is one `(function () { 'use strict'; ... })();` block. Keep new code inside it rather than adding globals. Sections, roughly in file order:

1. **DOM references** — `getElementById` lookups at the top of the IIFE.
2. **Storage keys** — `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Changing a key orphans players' saved data, so treat it as a compatibility decision.
3. **Adaptive performance** — `trackPerf` moves a `quality` level (0 full, 1 medium, 2 low) based on average frame time.
4. **Tuning tables** — `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (sky palettes per stage), `ENEMY_TYPES`, `BOSSES`. Most balance changes belong here, not in the update logic.
5. **Audio** — a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, the `sfx` table). Audio starts only after a user gesture.
6. **HUD and effects** — hearts, bombs, combo popups, stage banner, screen shake, hit flash.
7. **Input** — keyboard, touch joystick and buttons, and mouse, all writing into shared state (`keys`, `firing`, `joyVec`, `mouseActive`).
8. **Game state and logic** — `resetGame`, `update(dt)`, weapons (`fireWeapon`), bombs (`useBomb`), power-ups, enemy and boss spawning, the boss attack patterns in `BOSS_PATTERNS`, `loseLife`, `endGame`, pause.
9. **Rendering** — `draw()` and its helpers (`drawPlane`, `drawBossShip`, `drawClouds`).
10. **Main loop and start** — `loop(now)` runs on `requestAnimationFrame`. The start button calls `resetGame`.

## Gameplay facts to keep consistent

- Controls: arrows or WASD move, Space or hold-mouse fires, X or Shift drops a bomb, P or Esc pauses. Mobile uses a left-side drag joystick plus FIRE and BOMB buttons. The on-screen hint text (`#controlsHint`) must match any binding change.
- Difficulties are `easy`, `normal`, and `hard`. They set spawn rates, enemy fire chance, starting lives, starting bombs, and boss HP multiplier.
- A stage ends after `KILLS_PER_STAGE` (18) kills and ends in a boss fight. Stages cycle through `THEMES` and `BOSSES`.
- Score uses a kill-chain multiplier that resets through `breakChain`.
- The reduced-motion setting (`body.reduced-motion`) defaults to the OS `prefers-reduced-motion` value until the player changes it.

## Conventions

- Keep the game as a single self-contained HTML file unless the user asks for a split. Don't add a build step, bundler, or external runtime dependencies for small changes.
- Use `const` and `let`, arrow functions, and the existing 2-space indentation.
- Game-loop time is in seconds via `dt`. Tune by changing table values where possible.
- Respect accessibility hooks already present: `aria-live` announcements through `announce()`, the reduced-motion class, and the vignette for low health.
- The existing `localStorage` reads and writes are not wrapped in `try/catch`. If you add persistence, wrap it, since storage can throw in private windows or when site data is blocked. Fixing the existing calls is a reasonable separate change.

## Git

- Development branch for this repo: `claude/gifted-tesla-buiadt`. Commit and push there; don't push elsewhere without explicit permission.
- Do not open a pull request unless the user asks for one.
