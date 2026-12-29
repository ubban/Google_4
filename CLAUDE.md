# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free web project. Its only game is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single self-contained HTML5 canvas page.

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (inline `<script>`, wrapped in an IIFE).
- `README.md` — minimal project readme (currently just the title).

There is no build step, package manager, test suite, or bundler. Do not introduce one without being asked.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000
```

## Architecture of `index.html`

The script is organized as one IIFE with these areas, roughly in file order:

- **Config tables** — `DIFFICULTIES` (easy / normal / hard: spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (sky/cloud/sun palettes cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six stage bosses).
- **Persistence** — `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Reads happen at startup; writes happen on change and on game over for the best score.
- **Audio** — Web Audio synthesis (`beep`, `noiseBurst`), created lazily via `ensureAudio()` after a user gesture. No audio files.
- **Input** — keyboard (arrows/WASD move, Space fires, X or Shift bombs, P or Escape pauses), mouse/touch drag, and an on-screen joystick for touch devices. Keyboard state lives in `keys[e.code]`.
- **Canvas sizing** — fixed logical resolution `BASE_W × BASE_H` (480 × 720), scaled to fit by `resize()`.
- **Game state and loop** — `resetGame()` initializes state; `update(dt)` advances simulation; `draw()` renders; `loop(now)` drives the frame cycle via `requestAnimationFrame`.
- **Weapons and power-ups** — `fireWeapon()` (Vulcan / Laser, 3 power levels), `applyPowerUp()`, `useBomb()` (limited smart bombs that clear the screen and damage bosses).
- **Bosses** — `spawnBoss()`, `updateBoss(dt)`, and a library of attack patterns in `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring). `killBoss()` advances the stage.
- **Scoring** — `addScore()` applies a kill-chain multiplier; `breakChain()` resets it when the player takes damage.
- **Accessibility** — reduced-motion mode (toggles `body.reduced-motion` and disables screen shake and similar effects), respects `prefers-reduced-motion` by default, and uses an `announce()` live region for screen readers.
- **Performance** — `trackPerf(dt)` monitors frame time.

## Conventions

- Keep the project **single-file and dependency-free** unless the user asks otherwise. New code goes in `index.html`.
- Preserve the existing style: 2-space indentation, `const` for config tables, `camelCase` for functions and variables, `UPPER_SNAKE_CASE` for storage keys and top-level constants.
- Game-tuning numbers live in the config tables near the top of the script. Prefer changing those over hard-coding values deeper in the logic.
- Any new persisted setting should use the `skyfighter.` key prefix and be read defensively (fall back to a default when missing or malformed).
- Any new UI control should be keyboard-accessible and have an accessible name; respect `reducedMotion` for new motion effects.
- Keep `touch-action` and touch handling working. The page is designed for mobile as well as desktop.

## Verifying changes

There are no automated tests. To verify a change:

1. Open the page in a browser (or use the Playwright install in the cloud environment, which is pre-configured; do not reinstall it).
2. Play through at least one stage and one boss on the affected difficulty.
3. Check the browser console for errors.
4. For UI changes, check both desktop and a narrow mobile viewport.

## Git workflow

- Develop on feature branches (Claude sessions use `claude/<topic>`); push there rather than to the default branch.
- Write concise commit messages in the imperative mood, with a summary line and an optional body describing the why.
- Do not commit local secrets or editor/OS files.
- Only create a pull request when explicitly asked.

## Keeping this file current

Update this CLAUDE.md when the structure, commands, or conventions above change, for example when a new file is added, a new subsystem appears in `index.html`, or a workflow changes. Keep it factual and short; describe what is in the repository now, not plans.
