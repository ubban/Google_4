# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a
single-file HTML5 canvas game. There is no build step, no package manager, and no
test suite.

| File        | Purpose                                                        |
|-------------|----------------------------------------------------------------|
| `index.html`| The entire game: inline CSS, markup, and a single `<script>`.  |
| `README.md` | Minimal project readme.                                        |

Everything lives in `index.html`. Open it directly in a browser to play.

## Running and testing

- **Run:** open `index.html` in a browser (or serve the directory with any static
  server, e.g. `python3 -m http.server`).
- **Tests:** none exist. Verify changes by playing the game in a browser. For
  automated checks, use the pre-installed Playwright/Chromium (see the environment
  notes) rather than installing a new browser.
- **Lint/build:** none configured. Do not add tooling unless asked.

## Architecture of `index.html`

The file is organised top-to-bottom as: `<head>` meta and icon, `<style>`,
HUD/overlay/touch-control markup, then one `<script>` block (starts near line 422).

Key sections inside the script:

- **Storage keys** (`STORAGE_*` constants): `skyfighter.bestScore`,
  `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`.
  Persisted via `localStorage` (read directly, with no try/catch wrapper; a
  storage failure will throw, so guard any new storage access). Keep new persisted
  settings under the `skyfighter.` prefix.
- **Config tables:** `DIFFICULTIES` (easy/normal/hard: spawn rate, enemy speed,
  shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18),
  `THEMES` (sky palettes, cycled per stage), `ENEMY_TYPES` (grunt, interceptor,
  tank), `BOSSES` (six bosses, cycled by stage), `BOSS_PATTERNS` (attack pattern
  per boss index).
- **Audio:** `beep`/`noiseBurst` build sounds with the Web Audio API; `sfx.*`
  exposes named effects. Audio is initialised lazily by `ensureAudio()` on user
  gesture.
- **Game state:** top-level `let` variables (`lives`, `bombCount`, `stage`,
  `kills`, `player`, etc.) reset by `resetGame()`.
- **Loop:** `update(dt)` advances simulation, `draw()` renders, `loop(now)` drives
  both via `requestAnimationFrame`. `resize()` scales the canvas to a fixed
  480×720 logical size (`BASE_W`, `BASE_H`).
- **Weapons and power-ups:** `fireWeapon()` (Vulcan or Laser, levels 1–3),
  `applyPowerUp()` (`life`, `bomb`, `weapon`). Smart bombs via `useBomb()`.
- **Bosses:** `spawnBoss()`, `updateBoss()`, `killBoss()`, with radial / spread /
  spiral / homing / cross / double-ring attack helpers.
- **Flow:** `loseLife()`, `endGame()`, `togglePause()`, `showStageBanner()`.

## Controls

- **Keyboard:** arrow keys / WASD to move, Space to fire, `X` / Shift for a bomb,
  `P` / Escape to pause. Keys are tracked in the `keys` map by `e.code`.
- **Touch / pointer:** on-screen joystick and buttons (`#touchControls`), plus
  pointer drag on the canvas.
- **Reduced motion:** the `motionBtn` toggle (🎆/🚫) turns off screen shake, flash,
  and pulse effects. It also defaults to on when the OS requests
  `prefers-reduced-motion`. Choice is stored in `skyfighter.reducedMotion`.

## Conventions

- Keep the game as a **single self-contained HTML file** unless the user asks for a
  restructure. Do not split out modules, add a bundler, or add npm dependencies
  without being asked.
- Use **no external network dependencies** at runtime. The favicon is an inline
  SVG data URI; keep it that way.
- Preserve the **accessibility and mobile behaviour**: `prefers-reduced-motion`
  handling via the reduced-motion setting, `touch-action: none` on the game
  surface, safe-area insets in the HUD, and the phone-width layout.
- Match the existing style: 2-space indentation, `const`/`let`, plain functions,
  no framework. Game tuning values are kept in the config tables above, not
  hard-coded in logic, so prefer adding to those tables.
- When changing difficulty or balance, edit `DIFFICULTIES` / `ENEMY_TYPES` /
  `BOSSES` rather than scattering numbers through `update()`.

## Git workflow

- Develop on the branch assigned for the session (currently
  `claude/gifted-tesla-9t46ky`). Do not push to `main` without explicit permission.
- Do not open a pull request unless the user asks for one.
- Commit messages should describe the gameplay or code change in the imperative
  mood, with a short body where useful.

## Updating this file

Keep CLAUDE.md in sync with the code. When you add a new config table, storage key,
input binding, or game system, update the relevant section above in the same change.
