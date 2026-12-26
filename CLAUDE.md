# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a single-file, Raiden-style vertical shoot-'em-up rendered on a `<canvas>`.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`, ~lines 10–359), and JavaScript (`<script>`, ~lines 422–1667). |
| `README.md` | Placeholder title only. |

There is no build step, no `package.json`, no bundler, no framework, and no test suite. Open `index.html` in a browser to run the game.

## Running and verifying

- Run: open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- Tests: none exist. Verify changes by playing the game in a browser, and check the console for errors.
- Lint/format: none configured. Match the existing style (2-space indent, single quotes, semicolons).

## Code architecture (`index.html`)

The script is one IIFE (`(function () { 'use strict'; ... })();`). Everything is module-private; nothing is exported to `window`.

Key sections, in source order:

- **DOM references** — `const xxxEl = document.getElementById(...)` at the top of the IIFE. The HUD, overlay, touch controls, and buttons are all in the markup above the script.
- **Persistence** — `localStorage` keys prefixed `skyfighter.`: `bestScore`, `muted`, `difficulty`, `reducedMotion`.
- **Accessibility** — `announce()` writes to the `#srLive` live region. Reduced-motion mode (toggle button or `prefers-reduced-motion`) disables screen shake, flashes, and pulses.
- **Adaptive quality** — `trackPerf()` samples frame time over 45 frames and steps a `quality` level (0–2) up or down to hold roughly 40–56 FPS.
- **Difficulty** — `DIFFICULTIES` table (`easy` / `normal` / `hard`) sets spawn rates, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier. Changed via `setDifficulty()`.
- **Stages and themes** — `KILLS_PER_STAGE` kills advance the stage; `THEMES` cycles sky palettes; `BOSSES` lists six bosses in order (VANGUARD → TITAN), each with a palette and `hpMul`.
- **Enemies** — `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP, stage 2+). Spawned by `spawnEnemy()`.
- **Audio** — Web Audio synthesis only (`beep()`, `noiseBurst()`, `sfx.*`). No audio files. `ensureAudio()` must run from a user gesture. Mute state persists.
- **Input** — keyboard (arrows/WASD move, Space fire, X/Shift bomb, P/Esc pause), mouse/pointer (steer and click to fire), and touch (`joystickStart/Move/End`, FIRE and BOMB buttons).
- **Layout** — `resize()` scales a fixed `BASE_W × BASE_H` (480×720) logical canvas to the viewport.
- **Game state** — `resetGame()` initializes `player`, `bullets`, `enemies`, `enemyBullets`, `particles`, `powerUps`, and `boss`. `running`, `paused`, `lives`, `bombCount`, and score variables live in the same closure.
- **Weapons** — `fireWeapon()`: `vulcan` (spread shots) and `laser` (piercing lanes). Each has levels 1–3. `applyPowerUp('weapon')` raises the level, then toggles weapon type at max level.
- **Power-ups** — `maybeSpawnPowerUp()` drops `life`, `bomb`, or `weapon` pickups. `applyPowerUp()` applies them.
- **Bosses** — `spawnBoss()`, `updateBoss()`, `killBoss()`. Attack patterns are functions `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`, listed in `BOSS_PATTERNS`.
- **Core loop** — `update(dt)` (logic), `draw()` (rendering), and `loop(now)` (requestAnimationFrame driver). `dt` is clamped to 0.05 s. Logic runs only when `running && !paused`.
- **Lifecycle** — `loseLife()`, `endGame()`, `togglePause()`, `startBtn` click handler.

Rendering uses plain 2D canvas primitives in `drawPlane`, `drawBossShip`, `drawClouds`, and `draw`. Keep new sprites in this style rather than adding image assets.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split files. If you do split, update this document.
- Use `const`/`let`, `'use strict'` compatibility, and arrow functions as the existing code does.
- Tune gameplay by changing the constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`, `BOSS_PATTERNS`) rather than hard-coding numbers in logic.
- Any new user-facing state change should be announced through `announce()` for screen-reader users.
- Respect reduced-motion: gate new screen shake or flash effects behind the `reducedMotion` flag.
- Touch and keyboard controls must both keep working after any input change.
- Persisted keys must keep the `skyfighter.` prefix.

## Git

- Development branch: `claude/gifted-tesla-3axx91`. Commit and push there; do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
- Commit messages: short imperative summary; end with the attribution lines required by the session.
