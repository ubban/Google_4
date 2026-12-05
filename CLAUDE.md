# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a single self-contained HTML5 canvas page:

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–362), canvas element, and all game logic in one inline `<script>` (~lines 422–1667).
- `README.md` — minimal project readme.

There is no build step, no package manager, no bundler, no test suite, and no linter configured. Do not introduce any of these unless the user asks.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`) and visit it. No install is needed.

## Code layout (inside `index.html`)

The script is one IIFE (`(function () { 'use strict'; ... })();`). Major sections, in order:

1. **DOM references** — `document.getElementById(...)` lookups at the top. Element ids are load-bearing: renaming an id in the markup breaks the script silently or throws at startup.
2. **Storage keys** — `skyfighter.*` keys in `localStorage` for best score, mute, difficulty, and reduced motion.
3. **Adaptive performance** — `trackPerf` drops the `quality` level (0 full, 1 medium, 2 low) when frame time is poor.
4. **Tuning tables** — `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`. Balance changes usually belong here rather than in logic code.
5. **Audio** — a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, `sfx.*`). Audio is created lazily on the first user gesture, so keep calling `ensureAudio()` from input handlers.
6. **HUD and feedback** — hearts, bombs, combo pops, stage banner, screen shake, hit/bomb flashes, `announce()` for screen-reader text.
7. **Input** — keyboard (`keys[e.code]`), touch joystick and fire/bomb buttons, and mouse movement/fire on the canvas.
8. **Game state and entities** — `resetGame`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `spawnExplosion`, `addScore`/`breakChain` (kill-chain multiplier), `useBomb`, `fireWeapon`.
9. **Update** — `update(dt)` advances the simulation; `updateBoss(dt)` runs the boss state; `loseLife`, `killBoss`, `endGame`, `togglePause`.
10. **Boss patterns** — `BOSS_PATTERNS` plus helper emitters (`fireRadial`, `fireAimedSpread`, `fireCross`, `fireHomingSeeded`, etc.).
11. **Render** — `draw()` and drawing helpers (`drawPlane`, `drawBossShip`, `drawClouds`).
12. **Loop and start** — `loop(now)` drives `update` and `draw` via `requestAnimationFrame`; the start button triggers `resetGame`.

## Conventions

- **Single file.** Keep the game in `index.html` unless the user asks for a split. Do not add external CDN dependencies or network calls. The current file has none.
- **Vanilla JS only.** No frameworks, no ES module imports, no transpilation. Keep syntax compatible with current evergreen browsers and keep `'use strict'` intact.
- **Preserve the IIFE.** Do not leak new globals; new state should be `let`/`const` inside the IIFE.
- **Delta-time simulation.** Movement and timers use the `dt` passed into `update`. Don't hard-code per-frame increments.
- **Respect the pause and reduced-motion paths.** New effects should be skipped or dampened when `paused` or `reducedMotion` is set; screen shake already demonstrates the pattern.
- **Mobile parity.** Any new control must work through both the keyboard and the touch UI (`touchControls`, `actionZone`). Pointer-only features need a touch equivalent.
- **Accessibility.** Announce important state changes through `announce()` and keep the `aria`/`hidden` attributes on overlay elements consistent with their visibility.
- **Stored state.** Persist user preferences only under the existing `skyfighter.*` keys. Wrap new `localStorage` access in try/catch. The existing reads and writes are not guarded, so do not copy that pattern into new code.
- **Game balance** lives in the constant tables above. Prefer adjusting those values over special-casing logic.

## Making changes

- Read the surrounding section before editing; the file is large (~1,670 lines), so use targeted search (`grep -n`) instead of reading it whole.
- When adding a boss pattern, add it to `BOSS_PATTERNS` and reuse an existing emitter where possible.
- When adding an enemy or boss type, extend the matching table and check every place that reads its fields (spawn, update, draw, collision, score).
- Verify changes by loading the page in a browser and playing through: start, shoot, bomb, pause/resume, lose a life, reach a stage transition, and game over with a best-score update. There are no automated tests, so manual verification is the bar.
- Keep commits focused. The repository currently has a short history; match the existing imperative, descriptive commit style.

## Git workflow

- Develop on the branch specified for the session (currently `claude/gifted-tesla-mcm90j`). Do not push to other branches without explicit permission.
- Do not open pull requests unless the user explicitly asks.
