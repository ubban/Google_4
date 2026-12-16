# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in a browser. The whole game is a single self-contained file, `index.html` (inline CSS, inline JavaScript, HTML5 `<canvas>`). There is no build step, no bundler, no package manager, and no external dependencies.

Files:

- `index.html` — the entire game: markup, styles, and one IIFE-wrapped `<script>` (`'use strict'`).
- `README.md` — placeholder title only.
- `CLAUDE.md` — this file.

## Running and testing

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There is no test suite, linter, or build configured. Verify changes by playing the game in a browser: title screen, start, movement, firing, bombs, power-ups, a stage boss, pause, game over, and the difficulty and mute toggles.
- For a visual check, a headless Chromium with Playwright is fine. Use a phone-sized viewport as well as a desktop one, since the layout and touch controls are responsive.

## Code structure (`index.html`)

The file is organized in this order:

1. **`<style>`** — dark-theme CSS (`color-scheme: dark`). The HUD is a pill-style bar at the top, lives are shown as hearts, and bombs are shown as icons. The overlay is a glassmorphic card used for the title, pause, and game-over screens. Touch controls (joystick, fire, bomb) are layered over the canvas.
2. **Markup** — the canvas `#gameCanvas`, HUD elements, overlay, touch controls, and a hidden `aria-live` region (`#srLive`) for screen-reader announcements.
3. **Script** — a single IIFE containing:
   - DOM lookups and constants: `STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE` (18), `ENEMY_TYPES`, `BOSSES`, `THEMES`.
   - Persistence and settings: best score, mute, difficulty, and reduced-motion, all read and written through `localStorage`.
   - Audio: a small WebAudio synth (`sfx`, `beep`, `noiseBurst`) that starts only after a user gesture (`ensureAudio`).
   - HUD and effects: `renderHearts`, `renderBombs`, `flashHit`, `showComboPop`, `showStageBanner`, `screenShake`.
   - Input: keyboard (`keys` map by `e.code`), mouse on the canvas, and touch joystick and buttons.
   - Game state and loop: `resetGame`, `update(dt)`, `draw()`, and `loop(now)` driven by `requestAnimationFrame`. Each frame is a fixed-step update followed by a draw.
   - Weapons and bosses: `fireWeapon`, `applyPowerUp`, and the boss pattern generators (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`), plus `spawnBoss`, `updateBoss`, and `killBoss`.
   - Flow: `loseLife`, `endGame`, `togglePause`, and the start button handler.

### Game rules worth knowing

- **Stages:** a stage spawns enemies until `KILLS_PER_STAGE` (18) kills, then a boss appears. Boss HP is `(70 + stage * 35) * difficulty.bossHpMul * boss.hpMul`. Stage backgrounds cycle through `THEMES` with `(stage - 1) % THEMES.length`, and bosses cycle through `BOSSES` the same way.
- **Enemies:** `ENEMY_TYPES` entries have a `minStage` gate, so later enemy types only appear in later stages.
- **Difficulty:** `DIFFICULTIES` holds the per-level tuning (spawn timing, speed, and similar values). Spawn rate ramps up every 300 frames.
- **Score:** kills build a combo chain with a score multiplier, which resets on `breakChain`.

## Conventions

- Keep the game as one file unless the user asks for a split. Do not add a build system, framework, or npm dependencies without an explicit request.
- Keep the code in the existing style: 2-space indentation, single quotes in JS, `const`/`let`, arrow functions for callbacks, and `'use strict'` inside the IIFE.
- Do not add top-level globals. Everything new belongs inside the IIFE.
- Use `localStorage` only with the existing `skyfighter.*` key prefix, and keep reads and writes defensive, since storage can be unavailable in private windows.
- Preserve accessibility: keep the `aria-live` announcements (`announce`) in sync with important state changes, and respect `reducedMotion` for screen shake and flashes.
- Preserve mobile support. Touch handlers use `{ passive: false }` where they call `preventDefault`. Do not break the joystick or the fire and bomb buttons when changing layout.
- Keep the `<meta name="viewport">` and `touch-action: none` settings. Do not add page scrolling.

## Git workflow

- Develop on `claude/gifted-tesla-zk6jpq`. Commit and push only to that branch unless the user says otherwise.
- Do not open a pull request unless the user explicitly asks for one.
- Keep commit messages focused on the gameplay or code change they describe.

## Keeping this file current

Update this CLAUDE.md when the structure, rules, or workflow changes: new files, new game systems, renamed storage keys, or a new test or build step. Keep it factual and based on the code, and do not add speculative sections.
