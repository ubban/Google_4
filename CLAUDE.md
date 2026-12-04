# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up rendered on an HTML5 `<canvas>`.

| File        | Purpose                                                                 |
|-------------|-------------------------------------------------------------------------|
| `index.html`| The entire game: markup, CSS (`<style>`, ~lines 10–362) and JavaScript (`<script>`, ~lines 422–1667). |
| `README.md` | One-line project title.                                                  |

There is no build step, package manager, test suite, or linter configured. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`) and visit it. No install step is needed.

## Code architecture (`index.html`)

- **Single IIFE.** All JavaScript lives inside one `(function () { 'use strict'; ... })();` block. Nothing is exported to `window`; keep new code inside that scope.
- **Config constants** near the top of the script: `DIFFICULTIES` (easy/normal/hard tuning for spawn rate, enemy speed, shot chance, lives, bombs, boss HP), `KILLS_PER_STAGE`, `THEMES` (per-stage sky/cloud palettes), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six boss definitions).
- **Game loop.** `update(dt)` advances state, `draw()` renders, and `loop(now)` drives both via `requestAnimationFrame`. Delta time is used for movement.
- **Adaptive quality.** `trackPerf()` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low) to keep the frame rate up.
- **Weapons and power-ups.** `fireWeapon()`, `applyPowerUp()`, and the `fire*` pattern helpers (radial, spread, spiral, cross, homing, double ring) produce boss bullet patterns. Boss attack selection lives in `BOSS_PATTERNS` and `updateBoss()`.
- **Audio.** Synthesized with the Web Audio API via `beep()`, `noiseBurst()`, and the `sfx` helpers. `ensureAudio()` must run from a user gesture before audio starts. Mute state is stored and respected.
- **Input.** Keyboard (`keys` map, arrow keys/WASD, Space to fire, X or Shift for bomb, P or Esc to pause), mouse (move to steer, click to fire), and touch (`joystick*` drag zone plus on-screen fire and bomb buttons).
- **Rendering helpers.** `drawPlane()`, `drawBossShip()`, `drawClouds()`, and `spawnExplosion()` handle sprites and effects. Drawing is procedural; there are no image assets.
- **Responsive scaling.** The canvas uses a fixed logical size (`BASE_W = 480`, `BASE_H = 720`) and `resize()` scales it to the viewport.
- **Persistence.** `localStorage` keys are prefixed `skyfighter.`: `bestScore`, `muted`, `difficulty`, and `reducedMotion`. Read and write them defensively, since storage can be unavailable.
- **Accessibility.** `announce()` writes to an `aria-live` region, and a reduced-motion mode toggles the `reduced-motion` body class. Honour `prefers-reduced-motion` when adding effects.

## Conventions

- Keep the project as **one self-contained HTML file** unless the user asks for a split. Do not introduce frameworks, bundlers, or CDN dependencies without approval.
- Match the existing style: `const` by default, two-space indentation, single quotes in JavaScript, and short section comments using `// ---------- Name ----------`.
- Put new tunable numbers in the existing config objects (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding them in logic.
- Any new UI control needs a keyboard path and an accessible label, and touch controls should keep working on mobile widths.
- Persisted settings must use the `skyfighter.` prefix and be wrapped so that a storage failure does not break the game.

## Testing and verification

No automated tests exist. When changing game logic, verify manually in a browser:

1. Start a game, play through at least one kill-chain and one bomb use.
2. Check pause (P/Esc), mute, and difficulty persistence after a reload.
3. Reach a boss (kill count reaching `KILLS_PER_STAGE`) and confirm the boss bar and patterns work.
4. Check the layout at a phone-sized viewport and that touch controls respond.
5. Watch the browser console for errors.

If you have a headless browser available, a short Playwright script that loads the page and checks for console errors is a reasonable substitute for step 5.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-q7kx84`). Do not push to other branches without permission.
- Do not open pull requests unless the user explicitly asks.
- Commit messages should describe the gameplay or code change in the imperative mood, with a short body where useful.
