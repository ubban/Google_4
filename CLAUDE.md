# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-em-up that runs in a browser canvas. There is no build step, no package manager, no test suite, and no server code.

Files:

- `index.html` (~1,670 lines): the entire game. Inline CSS (`<style>`, lines 10–359), the canvas and HUD/overlay markup (lines 361–421), and one inline `<script>` IIFE (lines 422–1667) that holds all logic.
- `README.md`: a one-line stub. Keep it short unless the user asks for more.
- `CLAUDE.md`: this file.

## Running and testing

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests, linters, or build commands. Verify changes by loading the game in a browser and playing through the affected path. For scripted checks, Playwright with the pre-installed Chromium works.
- Keep the game as a single self-contained HTML file unless the user asks for a restructure. Do not add a bundler or framework by default.

## Code layout inside `index.html`

All game code lives in one IIFE with `'use strict'`. Major sections, in source order:

1. **DOM refs**: `const xEl = document.getElementById(...)` for every HUD and overlay element.
2. **Storage keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`, all in `localStorage`.
3. **Adaptive performance**: `trackPerf` samples frame time and steps a `quality` level (0 full, 1 medium, 2 low).
4. **Config tables**:
   - `DIFFICULTIES` (easy / normal / hard): spawn rates, enemy speed, shoot chance, starting lives and bombs, boss HP multiplier.
   - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
   - `THEMES`: six sky palettes that cycle with stage.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP, unlocks at stage 2).
   - `BOSSES`: six bosses (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN) with colours and HP multipliers.
5. **Audio**: lazily created `AudioContext` (`ensureAudio`), with `beep` and `noiseBurst` helpers. Sound effects are synthesized, not loaded from files. `EXPLODE_SFX` maps enemy types to explosion sounds.
6. **HUD and effects**: hearts/bombs rendering, hit flash, combo pop, stage banner, screen shake.
7. **Layout and input**: `resize` scales a `BASE_W × BASE_H` (480 × 720) logical canvas to the window. Keyboard, plus a touch joystick and fire/bomb buttons for touch devices.
8. **Game state**: `resetGame`, `update(dt)`, `spawnEnemy`, `spawnBoss`, `fireWeapon`, power-ups (`applyPowerUp`), `useBomb`, `breakChain`/`addScore` for combo multiplier, `loseLife`, `endGame`, `togglePause`.
9. **Boss patterns**: `BOSS_PATTERNS` is an array of bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring). `updateBoss` picks and runs them.
10. **Rendering**: `draw()` paints sky, clouds, planes, bosses, bullets, and HUD-adjacent effects on the canvas.
11. **Main loop**: `loop(now)` clamps `dt` to 50 ms, updates and draws only when running and not paused, then calls `requestAnimationFrame`.

## Controls

- Move: arrow keys or WASD
- Fire: Space (held)
- Bomb: X or Shift
- Pause: P or Escape
- Touch devices: on-screen joystick, fire button, bomb button (shown when touch is detected)

## Conventions

- Plain ES2015+ JavaScript with `const`/`let`, arrow functions, and no dependencies. Match the existing style: two-space indent, single quotes, section comments in the form `// ---------- Name ----------`.
- Keep all game constants in the config tables near the top of the script rather than scattering magic numbers.
- Accessibility features are intentional and should be preserved: `aria-live` announcements through `announce()`, a reduced-motion toggle that respects `prefers-reduced-motion`, and screen-shake and flash effects that the reduced-motion setting must disable.
- Persisted player preferences and best score go through the `skyfighter.*` `localStorage` keys. Reuse them rather than inventing new keys without need.
- Do not introduce external network calls, analytics, or remote assets.

## Git

- Development branch: `claude/gifted-tesla-49psei`. Push there; do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
