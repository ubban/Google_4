# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free front-end project. Its only substantial content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser as a single HTML5 canvas page.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`, ~lines 10–359), and JavaScript (`<script>`, ~lines 422–1667). |
| `README.md` | Minimal placeholder. Currently contains a stray timestamp line and no real documentation. |

There is no build step, package manager, test suite, or linter configured. Nothing is bundled or transpiled.

## Running and verifying

- **Run:** open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`) and visit it.
- **Verify changes:** there are no automated tests. Load the page, start a game, and exercise the change manually. For visual or layout changes, check both desktop and a narrow (phone-width) viewport, because the game has touch controls.
- Keep the game working as a single file. Do not split it into modules or add a build step unless the user asks for that.

## Code layout inside `index.html`

The script is one IIFE (`(function () { 'use strict'; ... })();`). Everything is closure-scoped; nothing is exported to `window`. Major sections, in order:

1. **DOM references:** `const` lookups by element id at the top of the IIFE. If you add a UI element, add its lookup here.
2. **Storage keys:** `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Keep the `skyfighter.` prefix for any new key.
3. **Adaptive performance:** `trackPerf` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low).
4. **Tuning tables:** `DIFFICULTIES` (spawn rates, enemy speed, shoot chance, starting lives and bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six designs, picked by `(stage - 1) % BOSSES.length` so they cycle, each with an `hpMul`). Balance changes usually belong here.
5. **Audio:** `ensureAudio`, `beep`, and `noiseBurst`. All sound is synthesized with the Web Audio API; there are no audio files. Audio starts only after a user gesture.
6. **HUD and UI helpers:** `renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`, `announce` (screen-reader live region), `setDifficulty`.
7. **Layout and input:** `resize` (canvas sizing), keyboard handlers, a touch joystick, and fire and bomb buttons. Mouse steering and clicking go through `canvasPointFromEvent`.
8. **Game state:** `resetGame` initializes the state variables (`score`, `lives`, `running`, `paused`, `gameOver`, `stage`, `kills`, and others).
9. **Entities and spawning:** `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `spawnExplosion`.
10. **Combat:** `fireWeapon` (Vulcan and Laser, three power levels), `useBomb`, `applyPowerUp`, and the boss attack patterns (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`).
11. **Update:** `update(dt)` advances the simulation, `updateBoss(dt)` drives boss phases, and `killBoss`, `loseLife`, `endGame`, and `togglePause` handle state transitions.
12. **Render:** `draw()` renders each frame. `drawPlane`, `drawBossShip`, and `drawClouds` do the sprite work. `loop(now)` is the `requestAnimationFrame` driver.

Game flow: start screen (overlay) → `resetGame` → `running` loop → stages advance every `KILLS_PER_STAGE` kills, ending in a boss → `loseLife` or `endGame` → overlay with stats. Best score is saved to `localStorage` on game over.

## Controls (keep the in-game hint in sync)

- **Keyboard:** arrows or WASD move, Space fires, X or Shift drops a bomb, P or Esc pauses.
- **Mouse:** move to steer, click to fire.
- **Touch:** drag the left zone to fly, tap FIRE, tap BOMB.

The hint text is in `#controlsHint` (around line 417). If you change a binding, update that text too.

## Conventions

- **Plain JavaScript, ES2015+ syntax, no dependencies.** Do not add libraries or CDN links without asking.
- **Keep everything in `index.html`** unless the user asks for a restructure.
- **Match the existing style:** 2-space indentation, single quotes in JS, `const` by default, arrow functions for callbacks, and short section comments with `// ---------- Name ----------` headers.
- **Respect reduced motion.** The `reducedMotion` flag (user setting, falling back to `prefers-reduced-motion`) should gate screen shake, flashes, and similar effects. New visual effects should honor it.
- **Accessibility:** announce important state changes through `announce()`, which feeds the `aria-live` region. Keep interactive controls as real `<button>` elements with `title` or label text.
- **Mobile-first layout:** the viewport meta disables user scaling. Test touch behavior when changing input code.
- **Pause correctly:** game logic must early-return when `paused` or `gameOver` is set, as `useBomb` already does.
- **Frame-rate independence:** `update(dt)` takes a delta time. Scale movement and timers by `dt`, not by frame count.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-e3ytkm`). Do not push to `main` without explicit permission.
- Commit messages should be short and imperative, with a body when the change needs explanation. The first commit, `Initial commit`, and the game commit (`Add Sky Fighter: ...`) show the expected tone.
- Do not create pull requests unless the user asks for one.
- Do not commit secrets or local settings files.

## Notes for future changes

- Balance is data-driven. Prefer adjusting `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, and `THEMES` over editing logic.
- Boss attack patterns are plain functions (`fire*` helpers) that push into `enemyBullets`. Each boss phase is a list of such pattern callbacks, defined near line 1373. Add new patterns alongside the existing helpers and wire them into a phase list. Player shots live in `bullets`; both arrays are filtered off-screen in `update`.
- `README.md` is a placeholder. If you are asked to document the project, update that file rather than adding a second top-level doc.
