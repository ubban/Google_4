# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-em-up played in the browser on an HTML5 `<canvas>`.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup (~360 lines), CSS in one `<style>` block, and JavaScript in one `<script>` block (~1,250 lines). |
| `README.md` | Placeholder title only. |

There is no build step, no package manager, no bundler, no framework, and no test suite. Nothing needs to be installed.

## Running and verifying

- **Run:** open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server` and visit `http://localhost:8000`).
- **Verify changes:** there are no automated tests or linters configured. Verify gameplay changes by loading the page in a browser and playing through the affected path. Check the browser console for errors, since the game has no other safety net.
- Keep the game working as a single file. Do not split it into modules or add a build step unless the user asks for that.

## Architecture of `index.html`

The script is one IIFE (`(function () { 'use strict'; ... })();`). It is organised by `// ---------- Section ----------` comments. Key sections, in file order:

1. **DOM references and constants**: `const x = document.getElementById(...)` lookups, `STORAGE_*` localStorage keys (all prefixed `skyfighter.`).
2. **Adaptive performance** (`trackPerf`): a rolling average of frame times moves a `quality` level (0 full, 1 medium, 2 low) up or down.
3. **Game data tables**:
   - `DIFFICULTIES` (easy / normal / hard): spawn rate, enemy speed, enemy shoot chance, starting lives, starting bombs, boss HP multiplier.
   - `KILLS_PER_STAGE` (18) and `THEMES` (six stage palettes that cycle with stage number).
   - `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), each with size, HP, speed, colours, score and the minimum stage it appears in.
   - `BOSSES` (six bosses, cycled by stage) with colours and HP multiplier.
   - `BOSS_PATTERNS` (~1,370–1,410): bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring) that bosses choose from.
4. **Audio**: a Web Audio API synth. `ensureAudio()` lazily creates the context on first user gesture. `beep()` and `noiseBurst()` build the sound effects, and the `sfx` object exposes named effects. Respect `muted`.
5. **HUD and effects helpers**: `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`, `announce` (screen-reader live region).
6. **Settings**: mute, reduced motion, and difficulty are stored in localStorage. Reduced motion defaults to the `prefers-reduced-motion` media query until the user toggles it.
7. **Canvas sizing** (`resize`): the logical canvas is fixed at 480×720 and CSS-scaled to fit the window, capped at 1.6×.
8. **Input**:
   - Keyboard: arrow keys / WASD for movement (via `keys[e.code]`), Space to fire, `P` or `Escape` to pause, `X` or Shift to bomb.
   - Touch: a virtual joystick (`joystickStart` / `joystickMove` / `joystickEnd`), a fire button, and a bomb button. Touch controls are shown only on touch devices.
   - Mouse: `mousemove` and `mousedown` on the canvas.
9. **Game state and actions**: `resetGame`, `fireWeapon` (Vulcan / Laser, 3 power levels), `useBomb`, `addScore` and the kill-chain multiplier (`breakChain`), `applyPowerUp`, `loseLife`, `killBoss`, `endGame`, `togglePause`.
10. **Update and spawn**: `update(dt)` is the per-frame simulation. `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `updateBoss`, and `rectsOverlap` (collision) live here.
11. **Drawing**: `draw()` renders everything each frame. `drawPlane`, `drawBossShip`, `drawClouds`, `spawnExplosion` handle visuals.
12. **Main loop**: `loop(now)` clamps `dt` to 50 ms, calls `trackPerf`, runs `update` and `draw` only while running and not paused, then requests the next frame. Start is wired to `startBtn`.

### Persistence

Only four localStorage keys are used. Every access is a plain `localStorage` call with no try/catch, so keep that in mind if you touch storage code (it can throw in some privacy modes):

- `skyfighter.bestScore`: high score, written at game over.
- `skyfighter.muted`: `'1'` or `'0'`.
- `skyfighter.difficulty`: `easy`, `normal` or `hard`.
- `skyfighter.reducedMotion`: `'1'` or `'0'`.

## Conventions

- **Style:** plain ES2015+ JavaScript inside the IIFE. Use `const` by default and `let` when reassigned. Keep `'use strict'`.
- **Naming:** constants in `UPPER_SNAKE_CASE` (`BASE_W`, `KILLS_PER_STAGE`); functions and variables in `camelCase`; DOM element variables named after their element id (`fireBtn`, `bossBarFill`).
- **Sections:** add new code under an existing `// ---------- Section ----------` banner, or add a new banner with the same format.
- **Game tuning:** change numbers in the data tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `KILLS_PER_STAGE`) rather than hard-coding them in logic.
- **Accessibility:** announce important state changes through `announce()` and keep the reduced-motion path working. Keep the overlay and buttons keyboard-reachable.
- **Dependencies:** none. Do not add external scripts, fonts or CDN links without a reason and the user's agreement.
- **Dev-time comments:** keep comments short and only where the intent is not obvious from the code.

## Git and branches

- Development branch for this session: `claude/gifted-tesla-h16hrc`. Push there with `git push -u origin claude/gifted-tesla-h16hrc`. Do not push to `main` without explicit permission.
- Commit messages should be short imperative summaries, with an optional body describing the gameplay or code change.
- Do not open a pull request unless the user asks for one.

## Safety notes for changes

- The game runs entirely client-side and stores only the four preference and score values listed above. Do not add network calls, analytics or new storage without the user asking for it.
- Be careful with `requestAnimationFrame` loops and audio contexts: avoid creating new ones per frame, and keep `ensureAudio()` as the only place the `AudioContext` is created.
