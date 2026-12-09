# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single self-contained HTML5 canvas page.

- `index.html` (~1,670 lines): the entire game. CSS is in a `<style>` block (starting around line 10), and all game logic is in one IIFE in a `<script>` block (starting around line 422). There are no build steps, no package manager, and no external dependencies.
- `README.md`: a one-line placeholder. Keep it accurate if you expand it.

There is no test suite, linter, or CI configured.

## Running and checking the game

- Open `index.html` directly in a browser, or serve the folder with any static server (e.g. `python3 -m http.server`). No install step is needed.
- Verify changes by actually playing: start a run, check HUD updates, pause/resume, bombs, boss fights, and the game-over overlay. For visual or layout changes, also check a narrow (phone-width) viewport, since the game ships touch controls.
- There are no automated tests. If you add a test harness, document how to run it here.

## Architecture of `index.html`

Everything sits inside one IIFE. Key pieces, roughly in file order:

- **DOM refs**: all `document.getElementById` lookups are grouped at the top of the script. Add new HUD/overlay element refs there.
- **Persistence**: `localStorage` keys are prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every access must be wrapped so the game still works when storage is unavailable (private mode, blocked site data).
- **Tuning tables**: `DIFFICULTIES` (spawn rates, enemy speed/shoot chance, lives, bombs, boss HP multiplier), `THEMES` (per-stage sky palettes, one per stage), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six bosses, one per stage cycle). Prefer changing these tables over hard-coding numbers in logic.
- **Audio**: Web Audio API only, created lazily through `ensureAudio()` (browsers require a user gesture). Sound effects go through `beep` / `noiseBurst` and the `sfx` map. Respect the mute setting.
- **Game loop**: `update(dt)` handles simulation, `draw()` handles rendering, and `loop(now)` drives them via `requestAnimationFrame`. Keep simulation and rendering separate.
- **Weapons and bombs**: `fireWeapon()` implements Vulcan/Laser with three power levels. Bombs clear the screen and damage bosses.
- **Bosses**: `spawnBoss()`, `updateBoss(dt)`, and the `fire*` pattern helpers (radial, aimed spread, columns, spiral, cross, homing, double ring) define boss attack patterns.
- **Accessibility and input**: reduced-motion support (`prefers-reduced-motion` plus a user toggle), a screen-reader live region (`announce()` / `srLive`), keyboard, mouse, and touch controls (virtual joystick, fire and bomb buttons). Keep these working when you touch input or HUD code.

## Conventions

- Keep the game as a **single file** unless the user asks for a split. Do not add a bundler, framework, or npm dependencies without explicit approval.
- Stay in vanilla JS (ES2015+ features already used in the file are fine). No TypeScript, no transpilation.
- Match the existing style: 2-space indentation, single quotes in JS, `const`/`let`, camelCase identifiers, UPPER_CASE for tuning tables.
- Keep the visual language consistent: pill-style HUD stats, the glassmorphic overlay card, and the blue sky gradient defaults.
- When changing balance, edit the constant tables first and mention the intended gameplay effect in the commit message.
- Do not add external CDN scripts, fonts, or analytics without asking.

## Git and workflow

- Default development branch for this session: `claude/gifted-tesla-hgwstz`. Push only to that branch unless told otherwise.
- Write commit messages in the imperative mood, with a short summary line and a body explaining the gameplay or code reason for the change.
- Do not create pull requests unless the user explicitly asks.
- Do not commit local-only or secret files (`.env`, credentials, `.claude/settings.local.json`).

## Known gaps

- No tests, linting, or formatting tooling exists yet.
- `README.md` contains only a title placeholder; there is no setup or license documentation.
- High score and settings persist per browser via `localStorage` only; there is no server-side storage.
