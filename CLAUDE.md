# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in a single HTML page on a `<canvas>`.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: inline CSS (`<style>`), markup/HUD/overlays, and one IIFE in `<script>` containing all game logic. (~1,670 lines.) |
| `README.md` | One-line project title. Minimal; keep it accurate if you expand it. |

There is no build step, no package manager, no test suite, and no linter configured. Do not add tooling unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`). No install is needed.

## Architecture of `index.html`

- **Single file.** Keep CSS, markup and JS in `index.html` unless the user asks for a split. Do not introduce a framework or bundler.
- **Scope.** All game code lives inside one `(function () { 'use strict'; ... })();` IIFE. Nothing is exposed on `window`; preserve that unless there is a reason to change it.
- **Fixed logical resolution.** `BASE_W = 480`, `BASE_H = 720`. The canvas is scaled to fit the viewport in `resize()`. Game coordinates should be written in these logical units.
- **Fixed-step-ish loop.** `loop(now)` computes `dt` (clamped to 0.05 s) and calls `update(dt)` then `draw()` while running and not paused. `trackPerf()` adapts a `quality` level (0–2) from a rolling 45-frame average; respect it when adding expensive effects.
- **Tunables are data.** Gameplay numbers live in top-level constants near the top of the script:
  - `DIFFICULTIES` (easy / normal / hard: spawn rate, enemy speed, shot chance, lives, bombs, boss HP multiplier)
  - `KILLS_PER_STAGE` (18) and `THEMES` (per-stage sky palettes; stage cycles through them)
  - `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`, with `minStage` gating)
  - `BOSSES` (six bosses, each with colors and `hpMul`)
  - `BOSS_PATTERNS` (attack patterns per boss, indexed by boss)
  Prefer changing these tables over hard-coding numbers in logic.
- **Power-ups.** Dropped by `maybeSpawnPowerUp()`: `life`, `bomb`, and `weapon`. `applyPowerUp()` handles them. Weapons are `vulcan` or `laser`, with levels 1–3; past level 3 the weapon type toggles and the level resets to 1.
- **Input.** Keyboard (Arrow keys or WASD to move via `keys`, Space fires, X/Shift bomb, P/Escape pause), mouse on the canvas, and on-screen touch controls (`moveZone` joystick, `fireBtn`, `bombBtn`). Any new control must work on both keyboard and touch.
- **Audio.** Synthesized with the Web Audio API (`beep`, `noiseBurst`, `sfx.*`). No audio files. `ensureAudio()` must run from a user gesture before sound plays.
- **Persistence.** `localStorage` only, with keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every read/write should tolerate storage being unavailable; keep new keys under the same prefix.
- **Accessibility.** Respect `prefers-reduced-motion` (the `reducedMotion` flag and `body.reduced-motion` class). Screen-reader announcements go through `announce()` into the `#srLive` region. Keep new HUD/overlay text readable at phone widths.
- **Rendering.** `draw()` and the `draw*` helpers render directly to the 2D context. Screen shake and flashes are driven by `screenShake()`, `flashHit()`, `flashBomb()`.

## Conventions

- Use plain ES2017+ JavaScript (`const`/`let`, arrow functions, template strings are fine). No transpilation.
- Match the existing style: two-space indent, single quotes in JS, short helper functions named as verbs (`spawnEnemy`, `applyPowerUp`).
- Keep the file self-contained. Inline SVG/data URIs are used for the favicon; avoid external network dependencies (fonts, CDNs, images) so the game works offline.
- Mobile first: the layout uses `viewport-fit=cover`, safe-area insets, and `touch-action: none`. Verify changes at phone-sized viewports.

## Working in this repo

- **Verify visually.** There are no automated tests. For gameplay or layout changes, open the page in a browser (or use the Playwright install available in the cloud environment) and play through a stage, or at minimum confirm the page loads without console errors.
- **Keep changes minimal.** Don't reformat unrelated code or split the file without being asked.
- **Git.** Develop on the branch assigned to the session. Commit with clear messages describing the gameplay or structural change. Don't open pull requests unless explicitly asked.
- **Update this file** when the structure, conventions, or commands change.
