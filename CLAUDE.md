# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is a single-page HTML5 canvas game, **Sky Fighter** — a Raiden-style vertical shoot-'em-up.

- `index.html` — the entire game: markup, CSS (`<style>`), and JavaScript (`<script>`) in one file (~1670 lines).
- `README.md` — minimal placeholder; no real project docs yet.

There is no build system, package manager, test suite, linter, or framework. Nothing needs to be installed.

## Running and testing

- Run it by opening `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`) and visit it.
- There are no automated tests. Verify changes by playing the game in a browser, checking desktop (keyboard) and mobile/touch controls, and confirming the console has no errors.
- For headless verification, Playwright with the pre-installed Chromium works (see environment notes); no project-level setup is required.

## Code architecture (inside `index.html`)

The game script is one IIFE (`(function () { 'use strict'; ... })();`). Key areas, roughly in file order:

- **DOM references** — top of the script; every element is looked up once by ID. The HTML IDs (e.g. `gameCanvas`, `overlay`, `startBtn`, `touchControls`, `bossBarWrap`) are load-bearing: renaming an element requires updating its `getElementById` call.
- **Persistence keys** — `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`, all prefixed `skyfighter.`. Changing a key silently resets that user setting or best score.
- **Config tables** — `DIFFICULTIES` (spawn rates, enemy speed/fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`. Prefer tuning values here rather than hard-coding numbers in logic.
- **Audio** — Web Audio synthesis only (`ensureAudio`, `beep`, `noiseBurst`, `EXPLODE_SFX`). No audio files. Audio must be started from a user gesture.
- **HUD / feedback** — `renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`, `flashHit`, `flashBomb`, plus the `srLive` live region for screen readers.
- **Input** — keyboard listeners (`keydown`/`keyup` writing to a `keys` map by `e.code`) and touch joystick + fire/bomb buttons. Pause is `P` / `Escape`; bomb is `X` / `Shift`; fire is `Space` (or held fire button); move is arrows or `WASD`.
- **Layout** — `resize()` scales a logical `BASE_W × BASE_H` (480 × 720) play field to the viewport. Game coordinates should stay in base units; `canvasPointFromEvent` handles conversion for pointer input.
- **Game state** — `resetGame()` initializes state; `update(dt)` advances the simulation; `draw()` renders; `loop(now)` drives both via `requestAnimationFrame`. Keep update and draw logic separate.
- **Weapons and bosses** — `fireWeapon`, `applyPowerUp`, and the boss pattern helpers (`fireRadial`, `fireAimedSpread`, `fireSpiralBurst`, `fireHomingSeeded`, etc.) with `updateBoss` / `killBoss`.
- **Lifecycle** — `loseLife`, `endGame` (updates best score), `togglePause`.

## Conventions

- Keep the game as a single self-contained `index.html` unless the user asks for a restructure. Do not introduce a bundler, framework, or npm dependencies without an explicit request.
- Use plain ES2015+ JavaScript and vanilla DOM/canvas APIs, matching the existing style (2-space indent, single quotes, `const`/`let`, arrow callbacks).
- Any new visual or audio effect should respect the reduced-motion setting (`reducedMotion`) and the mute setting (`muted`).
- Every new input path must work on both keyboard and touch; the game is meant to play on phones.
- Keep the HUD usable at phone width (no horizontal page scroll).
- Keep changes minimal and scoped; do not reformat unrelated parts of `index.html`.

## Git

- Development branch for this session: `claude/gifted-tesla-pncxnc`. Do not push to other branches without explicit permission.
- Commit messages should be concise and describe the gameplay or code change in the imperative mood.
