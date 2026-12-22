# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up, implemented as a single self-contained file:

- `index.html` (~1,670 lines) — all markup, CSS (`<style>`, starting ~line 10), and JavaScript (inline `<script>`, starting ~line 422) for the game.
- `README.md` — a one-line placeholder. Keep it accurate if you change what the project is.

There is no build system, package manager, test suite, linter, or CI configuration in the repo. Do not invent one; if you add tooling, document it here.

## Running the project

Open `index.html` directly in a browser, or serve the directory with any static server, e.g. `python3 -m http.server` from the repo root, then visit `http://localhost:8000/index.html`.

Verification is manual: play the game in a browser and check the behavior you changed. There are no automated tests to run.

## Architecture of `index.html`

The game lives in one IIFE (`(function () { ... })();`) so its state is private. Key pieces, in rough file order:

1. **DOM references** — `getElementById` lookups for HUD, overlay, touch controls, and buttons.
2. **Storage keys** — `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` in `localStorage`.
3. **Config tables** — `DIFFICULTIES` (easy/normal/hard: spawn timing, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes, cycled by stage), `ENEMY_TYPES` (grunt, interceptor, tank — `minStage` gates when each appears), `BOSSES` (six designs, cycled via `(stage - 1) % BOSSES.length`).
4. **Audio** — Web Audio synthesis via `ensureAudio()`, `beep()`, and `noiseBurst()`. No audio files are loaded.
5. **Game state and logic** — `resetGame()`, `update(dt)`, spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), weapons (`fireWeapon`, `applyPowerUp`), bombs (`useBomb`), boss attack patterns (`BOSS_PATTERNS` and the `fire*` helpers), and the death/stage flow (`loseLife`, `killBoss`, `endGame`, `togglePause`).
6. **Rendering** — `draw()`, `drawPlane()`, `drawBossShip()`, `drawClouds()`, all on a 2D canvas.
7. **Main loop** — `loop(now)` uses `requestAnimationFrame`, clamps `dt` to 0.05 s, updates only when `running && !paused`, and calls `trackPerf(dt)`.

### Logical resolution and scaling

The canvas is authored at `BASE_W = 480`, `BASE_H = 720` and scaled by `resize()`. Keep gameplay coordinates in this base space; do not hard-code CSS pixels in game logic.

### Adaptive quality

`trackPerf()` averages the last 45 frame times and steps a `quality` level (0 full, 1 medium, 2 low) up when the average is slower than ~40 FPS and down when faster than ~56 FPS. New visual effects should respect this level rather than assume full quality.

### Accessibility and reduced motion

- Reduced motion is stored in `skyfighter.reducedMotion` and defaults to the `prefers-reduced-motion` media query. When enabled, the `reduced-motion` body class suppresses screen shake, flashes, and pulses. Any new motion effect must honor it.
- Status changes are announced through the `#srLive` `aria-live` region via `announce()`. Use it for new state changes that matter to screen-reader users.
- Buttons and icons carry `title` or `aria-label` text; keep that when adding controls.

## Controls (keep in sync with the code)

| Action | Desktop | Touch |
|---|---|---|
| Move | Mouse (steer), Arrow keys / WASD | Drag left zone (joystick) |
| Fire | Click / hold, Space | Tap / hold FIRE |
| Bomb | X or Shift | Tap BOMB |
| Pause | P or Esc | ⏸ button |

Key handling is in the `keydown` / `keyup` listeners near the input section (~line 769). Touch controls are wired up around ~line 814. If you change a binding, update the `#controlsHint` text in the overlay as well.

## Conventions

- **Single-file app.** Keep HTML, CSS, and JS together in `index.html` unless the user asks for a split. Do not add a framework or bundler without an explicit request.
- **No external dependencies.** The page uses no CDN libraries. Keep it that way unless asked.
- **Game constants live in config tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`). Prefer adding data to these tables over adding special cases in logic.
- **Persist settings only through the existing `skyfighter.*` keys.** Wrap new `localStorage` access in the same defensive style used already, since storage may be unavailable.
- **Match the existing style:** two-space indentation, single quotes in JS, arrow functions for callbacks, and short comment banners like `// ---------- Section ----------` to delimit sections.

## Working in this repo

- Default development branch for this session: `claude/gifted-tesla-v7vjb1`. Do not push to other branches without explicit permission.
- Commit messages should be short and imperative, describing the gameplay or repo change (see existing history, e.g. "Add Sky Fighter: Raiden-style vertical shoot-em-up game").
- Before finishing a change to the game, load `index.html` in a browser and sanity-check the affected flow (start, play, pause, game over, and any stage/boss transition you touched). Note in your summary when you could not do this.
- Keep this file current: when you add a feature, change controls, or restructure the code, update the relevant section here in the same change.
