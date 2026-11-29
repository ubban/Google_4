# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

**Sky Fighter** — a Raiden-style vertical shoot-'em-up that runs in the browser. The entire game is one self-contained file, `index.html` (~1,670 lines): HTML markup, an inline `<style>` block, and one inline `<script>` IIFE. There are no external assets, no frameworks, and no network calls.

## Repository layout

| Path | Purpose |
| --- | --- |
| `index.html` | The whole game: markup, CSS, and JavaScript. |
| `README.md` | Placeholder title. Currently contains a stray timestamp line. |
| `CLAUDE.md` | This file. |

There is no `package.json`, build step, bundler, linter config, or test suite. Do not add tooling unless the user asks for it.

## Running and verifying

- Open `index.html` directly in a browser. No server is required.
- Verification is manual: play the game in a browser and check the behavior you changed. If you have a headless browser available, you can load the file via `file://` and drive it with Playwright, but nothing in the repo automates this.
- Syntax-check the inline script after edits, for example by extracting the `<script>` block into a scratch file and running `node --check` on it.

## Code architecture (inside `index.html`)

The script is wrapped in a single `(function () { 'use strict'; ... })();` IIFE. Nothing is exposed on `window`; keep it that way.

Major sections, roughly in file order:

1. **DOM references** — `document.getElementById(...)` lookups at the top of the IIFE.
2. **Storage keys** — `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` in `localStorage`.
3. **Adaptive performance** — `trackPerf(dt)` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low) when the average frame time drifts out of band.
4. **Config tables** — `DIFFICULTIES` (spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six sky palettes that cycle by stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, each with a name, colors, and an `hpMul`).
5. **Audio** — `ensureAudio()`, `beep()`, `noiseBurst()`, and an `sfx` object. Audio is created lazily on the first user gesture (`ensureAudio()` is called from input handlers).
6. **HUD and effects** — `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`, and `announce()` for screen-reader live text.
7. **Input** — keyboard (`keys[e.code]`), a touch joystick, fire and bomb buttons, and mouse aiming on the canvas.
8. **Game state and update** — `resetGame()`, `update(dt)`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `useBomb`, `fireWeapon`, `addScore`/`breakChain` (scoring multiplier), `loseLife`, `endGame`, `togglePause`.
9. **Power-ups** — `applyPowerUp(type)` handles `life`, `bomb`, and `weapon` (weapon upgrades go level 1→3, then switch between `vulcan` and `laser`).
10. **Boss patterns** — `BOSS_PATTERNS` is an array of bullet-pattern functions (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`). `updateBoss(dt)` picks among them; `killBoss()` handles defeat.
11. **Rendering** — `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()`. Drawing is plain Canvas 2D.
12. **Main loop** — `loop(now)` clamps `dt` to 50 ms, calls `trackPerf`, then `update` and `draw` while the game is running and not paused.

Key constants: the logical canvas is `BASE_W = 480` by `BASE_H = 720`, scaled to fit the window in `resize()`.

## Conventions

- **Single file.** Keep markup, styles, and script in `index.html` unless the user explicitly asks to split it.
- **Vanilla JavaScript and Canvas 2D only.** No libraries, no build step, no ES modules. Match the existing style: `const`/`let`, arrow functions for handlers, two-space indentation, single quotes in JS.
- **Tune by config tables.** Balance changes (speeds, spawn rates, HP, scores, difficulty) belong in `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, or `THEMES`, not scattered through the logic.
- **Respect the reduced-motion and quality settings.** New particle or shake effects should honor `reducedMotion` and the `quality` level, the same way existing effects do.
- **Keep accessibility hooks working.** Announcements go through `announce()`; the `srLive` region exists for that purpose.
- **Persist only through the existing `skyfighter.*` keys**, and wrap `localStorage` access so the game still runs if storage is unavailable.
- **Support both input methods.** Any control change must work with the keyboard, mouse, and the touch controls.

## Working agreements

- Develop on the branch the environment specifies (`claude/gifted-tesla-h9ysl6`). Do not push to other branches without permission.
- Do not create a pull request unless the user asks for one.
- Keep changes minimal and scoped to the request. This is a small codebase; avoid refactors that were not asked for.
- Commit messages and PR descriptions should follow the attribution rules provided by the session environment.
