# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas app.

Files:

- `index.html` — the entire game: inline CSS (`<style>`), markup (HUD, overlay, touch controls, canvas `#gameCanvas`), and one inline `<script>` IIFE with all game logic.
- `README.md` — a stub title. Keep it accurate if you change the project's description.

There is no build step, no package manager, no test suite, and no bundler. Do not add one unless the user asks.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- Verify changes by running the game in a browser and playing through the affected path. There are no automated tests; say so explicitly if you could not verify something in a real browser.
- Keep it working as a single file. Do not split the game into modules or add external assets unless asked.

## Code map (`index.html`)

Everything lives in one IIFE. Key sections, in file order:

- **Styles** (`<style>`, roughly lines 10–360): CSS variables are not used; colors are inline. Dark color scheme (`color-scheme: dark`). HUD is a flex row of pill-shaped `.stat` elements. Respect the `.reduced-motion` body class for any new animation.
- **DOM refs** (top of script): all `getElementById` lookups are cached as `const`s. Add new element refs there.
- **Storage keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Reuse the `STORAGE_*` constants; do not add raw string keys. Any new key should be namespaced under `skyfighter.`.
- **Adaptive quality** (`trackPerf`): frame times drive a `quality` level (0–2). Honor it when adding expensive effects.
- **Config tables**:
  - `DIFFICULTIES` — `easy` / `normal` / `hard`: spawn rates, enemy speed and shoot chance, starting `lives`, `bombs`, and `bossHpMul`.
  - `KILLS_PER_STAGE` — kills needed before a boss stage.
  - `THEMES` — six sky palettes, cycled per stage.
  - `ENEMY_TYPES` — `grunt`, `interceptor` (weaving), `tank` (multi-hit). `minStage` gates when each appears.
  - `BOSSES` — six boss designs, selected with `(stage - 1) % BOSSES.length`, with an `hpMul`.
  - `BASE_W` × `BASE_H` = 480 × 720 logical canvas; `resize()` scales it to the window (max 1.6×).
- **Audio**: Web Audio API, created lazily in `ensureAudio()` after a user gesture. Helpers: `beep`, `noiseBurst`, `panFor`. Respect `muted`.
- **Game state**: module-level `let`s, initialized in `resetGame()`. Main loop: `update(dt)` (logic) then `draw()` (render), driven by `loop(now)` via `requestAnimationFrame`. `dt` is clamped to 50 ms.
- **Weapons and bombs**: `fireWeapon()` (Vulcan/Laser, 3 power levels each), `useBomb()` (clears the screen, damages bosses), `applyPowerUp(type)`.
- **Bosses**: `spawnBoss()`, `updateBoss(dt)`, `killBoss()`, with attack patterns in `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring).
- **Scoring**: `addScore(base)` applies the kill-chain multiplier; `breakChain()` resets it.
- **Lifecycle**: `loseLife()`, `endGame()`, `togglePause()`, `startBtn` click handler (starts/resumes).

## Controls (keep these in sync with the README/overlay if changed)

- Move: Arrow keys or WASD. Mouse/pointer steers the plane while hovering the canvas. Touch uses an on-screen joystick.
- Fire: Space (hold), or the on-screen fire button.
- Smart bomb: X or Shift, or the on-screen bomb button.
- Pause: P or Escape.

## Conventions

- Plain HTML, CSS and vanilla JavaScript (ES2017+ features already in use, such as arrow functions and `const`/`let`). No frameworks, no npm dependencies, no CDN scripts.
- Keep the existing style: two-space indentation, single quotes in JS, short section comments with `// ---------- Name ----------` headers.
- Game code is one IIFE with `'use strict'`. Do not leak globals.
- Every user-visible string should stay accessible: announce important state changes through `announce()` (the `aria-live` region), and keep new controls keyboard- and touch-reachable.
- Mobile first: the layout must work at phone width with no page scroll (`overflow: hidden` on html/body is intentional), and touch handling sets `touch-action: none`.
- Tune gameplay via the config tables above rather than hard-coding magic numbers in update logic.

## Git and workflow

- Default working branch for scheduled/automated work: `claude/gifted-tesla-2f3d5u`. Do not push to other branches without explicit permission.
- Commit messages should be imperative and describe the gameplay or code change ("Add …", "Fix …", "Tune …").
- Do not create pull requests unless the user explicitly asks for one.
- Do not commit secrets or local settings files.

## Notes for future changes

- The game is intentionally a single file. Large refactors should preserve that unless the user asks otherwise.
- When adding a new enemy, boss, or pattern, update the relevant config table and check the stage-gating logic (`minStage`, `BOSSES` cycling) so it still plays through all stages.
- When changing difficulty numbers, check all three `DIFFICULTIES` entries together so the ordering (easy < normal < hard) still holds.
