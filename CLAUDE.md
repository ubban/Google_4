# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. It is a single static file with no build step:

- `index.html` — the entire game: inline CSS (`<style>`), the HTML/HUD/overlay markup, and one inline `<script>` block containing the game logic, wrapped in an IIFE with `'use strict'`.
- `README.md` — placeholder; currently contains only the repo title and a stray timestamp line.

There is no `package.json`, bundler, framework, test suite, linter, or CI configuration.

## Running the game

Open `index.html` directly in a browser. No install or server is required. For a quick local server (optional), any static server works, e.g. `python3 -m http.server` from the repo root, then visit `http://localhost:8000`.

## Code layout (inside `index.html`)

Roughly in order within the `<script>` block:

1. **DOM references** — `getElementById` lookups for the canvas, HUD, overlay, touch controls, and boss bar.
2. **Persistence keys** — `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Reads/writes must tolerate missing or blocked storage.
3. **Audio** — a lazily created Web Audio context (`ensureAudio`), with `beep`, `noiseBurst`, and a named `sfx` set. Audio is initialized on the first user gesture.
4. **Tuning constants** — `DIFFICULTIES` (spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (one sky palette per stage), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six stage bosses, each with a name, colors, and HP multiplier).
5. **Input** — keyboard (`keys` map plus `keydown`/`keyup` handlers), on-screen joystick and fire/bomb buttons for touch, and mouse aiming on the canvas.
6. **Game state & lifecycle** — `resetGame`, `endGame`, `loseLife`, `togglePause`.
7. **Entities & spawning** — `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `spawnExplosion`, `applyPowerUp`.
8. **Weapons & bombs** — `fireWeapon`, `useBomb`, plus the boss bullet-pattern helpers (`fireRadial`, `fireAimedSpread`, `fireSpiralBurst`, `fireHomingSeeded`, etc.) and the `BOSS_PATTERNS` table.
9. **Update / draw** — `update(dt)` (fixed-step game logic), `updateBoss`, `draw()` (all canvas rendering), and `loop(now)` (the `requestAnimationFrame` driver).
10. **Start** — the `startBtn` click handler kicks off the first game.

Rendering is all canvas 2D. The HUD is ordinary DOM positioned over the canvas.

## Conventions

- **Keep it a single file** unless the user asks for a split. Do not add a build system, package manager, or framework without an explicit request.
- **Preserve the IIFE and `'use strict'`** wrapper; keep game state inside it rather than on `window`.
- **Put tuning values in the constant tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) instead of hard-coding magic numbers in update/draw code.
- **Respect the base resolution.** The canvas logical size is `BASE_W = 480`, `BASE_H = 720`; `resize()` scales it to the viewport. Coordinates in game logic should use these base units.
- **Accessibility and motion:** honor the reduced-motion setting (`reducedMotion`) when adding screen shake, flashes, or other motion effects, and keep `srLive` announcements for important state changes.
- **Mobile first-class:** the layout must work at phone widths with touch controls. Keep `touch-action: none` on game surfaces and avoid horizontal scroll.
- **Keep the dark theme.** Colors are defined in the CSS and in `THEMES`; use the existing palette values as a reference when adding visuals.

## Verifying changes

Since there is no test or build tooling, verify by running the game:

1. Open `index.html` in a browser (desktop and, if the change touches layout or input, a mobile-sized viewport).
2. Exercise the affected path: start a game, move/fire, use a bomb (`X` / `Shift`), pause (`P` / `Esc`), change difficulty, toggle mute and motion, and reach a stage boss if the change touches bosses or stages.
3. Check the browser console for errors.
4. For UI or layout changes, take a screenshot before and after where practical.

If you add tooling (tests, linting, a build), document the exact commands here and update this section.

## Git

- Default development branch for automated work: `claude/gifted-tesla-67mrw9`.
- Commit with clear messages describing the gameplay or code change.
- Do not open pull requests unless explicitly asked.

## Known gaps

- `README.md` is a placeholder and does not describe the game; update it when the project's purpose or usage changes.
- No automated tests exist. Behavior changes to scoring, spawning, or boss patterns are currently verified only by manual play.
