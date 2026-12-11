# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a single-page HTML5 canvas game.

- `index.html` — the entire game: markup, CSS, and JavaScript in one file (~1,670 lines).
- `README.md` — minimal; currently only a title.

There is no build step, bundler, package manager, test suite, or linter. Do not add tooling unless the user asks for it.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`). No install step is needed.

## Architecture of `index.html`

The file has three sections, in order:

1. **`<style>`** (~lines 10–362) — CSS for the full-screen container, the canvas, the pill-style HUD (hearts for lives, bomb counter, weapon stat), the stage banner, combo popups, and the glassmorphic overlay card. It includes a `body.reduced-motion` class that disables animations.
2. **Markup** (~lines 363–421) — the `<canvas id="gameCanvas">`, HUD elements, the stage banner, mobile controls, and the start/pause overlay.
3. **`<script>`** (~lines 422–end) — all game logic, in one IIFE-style scope. Its main parts are:
   - **Persistence** — `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every read and write should tolerate storage being unavailable.
   - **Tuning tables** — `DIFFICULTIES` (spawn timing, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, and `BOSSES`. Balance changes should usually be made here rather than in the update loop.
   - **Audio** — a small WebAudio synth (`beep`, `noiseBurst`) with named sound effects. Audio is created lazily via `ensureAudio()` after a user gesture.
   - **Input** — keyboard (arrows/WASD to move, Space to fire, X/Shift for a smart bomb, P/Escape to pause), pointer and touch drag, and a virtual joystick for mobile.
   - **Game state** — `resetGame()` builds the `player` object and resets counters. `update(dt)` runs the simulation (movement, firing, spawning, collisions, power-ups). `draw()` renders each frame. `loop(now)` is the `requestAnimationFrame` loop; it passes a variable `dt` capped at 50 ms, and skips update/draw while paused or not running.
   - **Weapons and bosses** — `fireWeapon()` handles Vulcan and Laser at up to 3 power levels. `BOSS_PATTERNS` and the `fire*` helpers (radial, spread, spiral, cross, homing, double ring) implement boss attack patterns. `updateBoss`, `killBoss`, and `spawnBoss` manage boss fights.
   - **Scoring** — a kill-chain multiplier (`addScore`, `breakChain`) and a best score saved on game over.

Rendering uses a logical resolution of `BASE_W = 480`, `BASE_H = 720`, scaled by `resize()`. Keep gameplay coordinates in that logical space.

## Conventions

- **Keep it one file.** The game is deliberately a single self-contained HTML file with no external dependencies. Do not split it into modules or add CDN scripts without asking.
- **Match the existing style.** Two-space indentation, single quotes in JavaScript, `const` for tuning values, and `camelCase` for functions and variables.
- **Put tunables in tables.** Enemy stats, difficulty values, and boss definitions belong in the constant tables near the top of the script, not hard-coded in logic.
- **Respect the accessibility and mobile hooks.** Preserve `reduced-motion` handling (`body.reduced-motion`), mute and pause behavior, the dark theme (`color-scheme: dark`), and touch controls. Keep the viewport meta and `touch-action: none` settings.
- **Guard browser APIs.** Wrap `localStorage`, audio, and motion-sensor calls so the game still runs when they are missing or blocked.

## Verifying changes

Since there are no automated tests:

- Load `index.html` in a browser and play through at least one stage transition and a boss fight after gameplay changes.
- Check all three difficulty levels when changing tuning values.
- Test pause/resume, mute, the best-score persistence across reloads, and game over.
- For layout or HUD changes, check both a desktop viewport and a narrow phone-sized viewport.
- For a headless check, Playwright with the pre-installed Chromium is sufficient. Load the page, confirm there are no console errors, and take a screenshot.

## Git workflow

- Development branch for this session: `claude/gifted-tesla-2j9fp2`. Commit and push there with `git push -u origin <branch>`.
- Write clear commit messages that describe the gameplay or code change.
- Do not open pull requests unless the user asks for one.
