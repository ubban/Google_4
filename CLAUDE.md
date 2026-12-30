# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a single-file, browser-based vertical shoot-em-up (Raiden-style). There is no build step, no package manager, and no test suite.

- `index.html` — the entire game: markup (~lines 1–360), CSS (`<style>`, ~lines 10–359), and JavaScript (`<script>`, ~lines 422–1667).
- `README.md` — a minimal placeholder; it has no setup instructions.

To run the game, open `index.html` in a browser. Nothing needs to be installed.

## Layout of `index.html`

- **Markup**: a `#container` holding a `<canvas id="gameCanvas">`, HUD elements (score, best, multiplier, weapon, hearts, bombs, boss bar), the top-bar buttons (mute, reduced-motion, pause), touch controls (`#moveZone`, `#fireBtn`, `#bombBtn`), and the start/pause `#overlay` with difficulty buttons (`.diffBtn`) and `#startBtn`.
- **Script**: one IIFE (`(function () { 'use strict'; ... })();`). Everything is private to the closure; nothing is exposed on `window`. Keep it that way unless there is a clear reason.

Major sections inside the script, in source order:

1. DOM lookups and `STORAGE_*` keys (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`) persisted in `localStorage`.
2. Adaptive performance (`trackPerf`) — drops a `quality` level (0 full, 1 medium, 2 low) when frame time is high.
3. Tuning tables: `DIFFICULTIES`, `KILLS_PER_STAGE` (18), `THEMES` (stage backgrounds), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, ordered by stage).
4. Audio — a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, the `sfx` object). Sounds are generated, not loaded from files.
5. HUD and feedback helpers (`renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`, `flashHit`).
6. Input — keyboard (`keys[e.code]`), mouse on the canvas, and touch joystick/buttons.
7. Game state — `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `applyPowerUp`, `useBomb`, `fireWeapon`, `loseLife`, `endGame`, `togglePause`.
8. Boss attacks — `BOSS_PATTERNS` (an array of pattern lists, one per boss), `updateBoss`, `killBoss`, and bullet helpers (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`).
9. Rendering — `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`.
10. Main loop — `loop(now)` calls `update` and `draw` via `requestAnimationFrame`. `dt` is clamped to 50 ms.

## Conventions

- **Plain HTML/CSS/JS only.** Do not add a bundler, framework, or npm dependencies unless the user asks for one.
- **Keep it one file.** New code goes into `index.html` in the matching section, not into new modules.
- **Match the existing style:** 2-space indentation, single quotes in JS, `const`/`let` (no `var`), arrow functions for callbacks, and short section comments in the `// ---------- Name ----------` form.
- **Tuning values are data.** Change balance (speeds, HP, spawn rates, scores, boss patterns) in the tables and pattern arrays rather than hard-coding numbers in logic.
- **Accessibility matters here.** Respect the reduced-motion toggle (`reducedMotion`) when adding shake, flash, or pulse effects. Announce important state changes through `announce()` (the `#srLive` region). Keep `aria-*` labels and `title` text on buttons current.
- **Support touch and keyboard.** Any new control needs a keyboard path and a touch path, not just mouse.
- **Canvas coordinates** use the fixed logical size `BASE_W × BASE_H` (480 × 720); `resize()` scales the canvas to fit the window.

## Controls (for reference when testing)

- Keyboard: Arrows/WASD move, Space fires, X or Shift bombs, P or Esc pauses.
- Mouse: move to steer, click to fire.
- Touch: drag left side to fly, FIRE and BOMB buttons on the right.

## Testing

There is no automated test suite. Verify changes by:

1. Opening `index.html` in a browser (or a headless browser such as Playwright) and checking the browser console for errors.
2. Playing through the affected path: start, fire, collect power-ups, use a bomb, reach a stage change (every 18 kills), fight a boss, lose lives, and reach game over.
3. Checking all three difficulties, pause/resume, mute, and the reduced-motion toggle, when relevant.
4. Checking a narrow viewport or touch emulation if you touched the controls or layout.

If you add a test harness, document how to run it here.

## Git

- Develop on the branch assigned to the session (currently `claude/gifted-tesla-ahr9ym`). Do not push to `main` without explicit permission.
- Write commit messages that describe the gameplay or code change, for example "Tune BEHEMOTH column speed" or "Fix boss bar not hiding after game over".
