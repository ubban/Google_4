# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up implemented as a single-page HTML5 canvas game.

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–362), canvas/HUD/overlay markup (~lines 363–421), and game logic (inline `<script>`, starting ~line 422). About 1,670 lines.
- `README.md` — a stub (title only). Keep it short; put detailed docs in this file or in the README only if asked.

There is no build step, no package manager, no bundler, no framework, and no test suite. Do not introduce any of these unless the user asks.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`). Nothing needs to be installed.

## Code structure of `index.html`

All game code lives in one IIFE (`(function () { 'use strict'; ... })();`). Keep it that way — do not leak globals.

Roughly in order inside the script:

1. **DOM references** — `document.getElementById(...)` lookups grouped at the top. Add new element refs here.
2. **Tuning tables** — `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`. Balance changes should go here rather than into logic.
3. **Persistence** — `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every read/write must tolerate storage being unavailable.
4. **Audio** — Web Audio synthesis (`beep`, `noiseBurst`, `ensureAudio`). No audio files are shipped; sounds are generated at runtime. `ensureAudio()` must be called from a user gesture.
5. **HUD / effects** — hearts, bombs, combo popups, stage banner, screen shake, hit flash.
6. **Input** — keyboard (`keys[e.code]`), mouse on canvas, and touch controls (virtual joystick + fire/bomb buttons).
7. **Game state and loop** — `resetGame()`, `update(dt)`, and the draw functions (`drawPlane`, `drawBossShip`, etc.) driven by `requestAnimationFrame`.
8. **Gameplay systems** — spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), scoring with kill-chain multiplier (`addScore`, `breakChain`), weapons (`fireWeapon`, levels 1–3), bombs (`useBomb`), power-ups (`applyPowerUp`), boss patterns (`fireRadial`).

Canvas logical size is `BASE_W × BASE_H = 480 × 720`, scaled to fit the viewport by `resize()`. Coordinates in game logic use this logical space, not CSS pixels.

## Conventions

- **Vanilla JS only.** ES2015+ syntax is fine (`const`/`let`, arrow functions, template literals). No transpilation, no `import`/`export`.
- **Single file.** Prefer editing `index.html` in place over splitting it into modules unless the user asks for a restructure.
- **Match the existing style:** 2-space indentation, single quotes in JS, `const` by default, camelCase for functions and variables, UPPER_SNAKE for tuning tables and constants.
- **Respect the accessibility settings.** There is a reduced-motion toggle (`reducedMotion`, which defaults from `prefers-reduced-motion` and is stored under `skyfighter.reducedMotion`) and a live-region announcer (`announce()`, backed by `#srLive`). New visual effects that shake, flash, or pulse should check `reducedMotion`. Changes to HUD text should consider `srLive`.
- **Mobile is a first-class target.** Any new control needs a touch path as well as keyboard/mouse, and the layout must hold at phone width. Keep `touch-action` and `preventDefault` behavior consistent with the existing touch handlers.
- **Keep game feel data-driven.** Prefer adjusting values in the tuning tables over hard-coding numbers into `update()`.

## Making changes

- Read the relevant section before editing; the file is large, so use `Grep` for the function or constant you need rather than reading it whole.
- Because there are no tests, verify changes by actually running the game in a browser (or with the Playwright setup in the environment) and exercising the path you touched: start, fire, bomb, pause, game over, and difficulty switching are the core flows.
- Check the browser console for errors after changes. A single uncaught exception inside `requestAnimationFrame` stops the game.
- Don't commit generated or scratch files to the repo. Use the scratchpad directory for screenshots and throwaway scripts.

## Git

- Default development branch for this session: `claude/gifted-tesla-1ljdjp`. Push there with `git push -u origin <branch>`.
- Do not open a pull request unless the user explicitly asks for one.
- Commit messages should describe the gameplay or code change in the imperative mood, with a short body where it helps.
