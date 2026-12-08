# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo ("Google_4") is a small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up.

- Entire game lives in one file: `index.html` (~1,670 lines: inline `<style>` plus one inline `<script>` wrapped in an IIFE).
- No build step, no package manager, no framework, no tests. Open the file in a browser to run it.
- `README.md` is a placeholder; there is no other documentation.

## Repository layout

```
index.html   # The whole game: markup, CSS, and JavaScript
README.md    # Minimal placeholder
CLAUDE.md    # This file
```

## Running and verifying

- Run: open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There is no automated test suite or linter configured. Verify changes by loading the game in a browser and playing through the affected behavior (start, shoot, bomb, pause, boss fight, game over).
- For UI or layout changes, check both desktop and phone-sized viewports; the game supports touch controls.

## Code structure inside `index.html`

The script is a single IIFE. Key sections, roughly in file order:

- **DOM references** – `document.getElementById(...)` lookups at the top of the IIFE.
- **Tuning constants**
  - `DIFFICULTIES` – `easy` / `normal` / `hard` spawn rates, enemy speed, shot chance, starting `lives` and `bombs`, and `bossHpMul`.
  - `KILLS_PER_STAGE` – kills required to advance a stage (currently 18).
  - `THEMES` – six sky palettes, cycled per stage.
  - `ENEMY_TYPES` – `grunt`, `interceptor` (weaving), `tank` (4 HP, stage 2+).
  - `BOSSES` – six bosses (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN) with colors and `hpMul`.
- **Persistence** – `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). All reads/writes are per-browser only.
- **Audio** – a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, `sfx.*`). No audio files.
- **Input** – keyboard (`keys` map), mouse on canvas, and on-screen touch joystick / fire / bomb buttons.
- **Game state** – `resetGame()` builds `player`, and the `update(dt)` / `draw()` / `loop(now)` trio runs the fixed frame loop via `requestAnimationFrame`. The canvas is a logical `480 x 720` (`BASE_W`, `BASE_H`) scaled by `resize()`.
- **Weapons and power-ups** – `fireWeapon()` implements `vulcan` and `laser`; `applyPowerUp()` handles weapon and other drops.
- **Bosses** – `BOSS_PATTERNS` plus helpers (`fireRadial`, `fireAimedSpread`, `fireCross`, `fireHomingSeeded`, …); `updateBoss()` and `killBoss()` advance `stage`.
- **Accessibility** – `announce()` writes to a live region (`srLive`); a reduced-motion toggle; `screenShake` and flash effects respect it.

## Controls (for reference when testing)

- Move: arrow keys or WASD.
- Fire: Space (hold), or hold the on-screen fire button / mouse.
- Smart bomb: X or Shift (also the bomb button).
- Pause: P or Escape.

## Conventions

- Keep the game as a single self-contained file unless the user asks to split it. Do not add a build step, bundler, or npm dependencies without asking.
- Preserve the existing style: `const` for config, camelCase identifiers, 2-space indentation, single quotes in JS.
- Keep the code inside the IIFE; don't add new globals.
- Tune gameplay by changing the constants at the top of the script (`DIFFICULTIES`, `KILLS_PER_STAGE`, `ENEMY_TYPES`, `BOSSES`) rather than hard-coding numbers in logic.
- Anything the player should notice (score, weapon change, boss warning, stage change) should be announced to screen readers via `announce()` where that pattern already exists.
- Do not add external CDN scripts or fonts; the game is meant to work offline from one file.

## Git

- Development branch for this work: `claude/gifted-tesla-jsq4it`.
- Commit messages: short imperative summary, followed by a body if needed.
