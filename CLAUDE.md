# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up built as a single self-contained HTML5 canvas game.

- `index.html` — the entire game: inline `<style>`, markup, and one IIFE `<script>` (~1,650 lines). No build step, no dependencies, no bundler.
- `README.md` — minimal project readme.

There is no package.json, test suite, or linter configured. To run the game, open `index.html` in a browser (or serve the directory with any static server).

## Repository layout and conventions

- Keep the game as a single file unless the user asks for a split. Do not introduce a build system, framework, or npm dependencies without explicit approval.
- All game code lives inside the `(function () { 'use strict'; ... })();` IIFE. Do not leak globals.
- Styling is inline in `<style>`; HUD and overlay elements are plain DOM positioned over the canvas.
- Use the existing naming style: `camelCase` for functions and variables, `SCREAMING_SNAKE_CASE` for config constants (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`, `THEMES`, `KILLS_PER_STAGE`), and `STORAGE_*` for `localStorage` keys.

## Code map (`index.html` script)

Approximate locations; line numbers drift as the file changes, so search by name.

| Area | Key identifiers |
|---|---|
| DOM refs and storage keys | `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` |
| Adaptive quality | `trackPerf`, `quality` (0 full / 1 medium / 2 low) |
| Difficulty tuning | `DIFFICULTIES` (easy / normal / hard: spawn rate, enemy speed, shot chance, lives, bombs, boss HP multiplier) |
| Stage visuals | `THEMES` (background palettes, cycled per stage) |
| Enemies and bosses | `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (roster of 6, cycled by stage), `BOSS_PATTERNS` and `fire*` helpers |
| Audio | `ensureAudio`, `beep`, `noiseBurst`, `sfx` (Web Audio, muted state persisted) |
| Input | `keydown`/`keyup` handlers, touch joystick (`joystick*`), mouse steering on canvas, `FIRE`/`BOMB` touch buttons |
| Game state | `resetGame`, `update(dt)`, `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause` |
| Weapons and power-ups | `fireWeapon` (Vulcan/Laser, 3 levels), `applyPowerUp`, `maybeSpawnPowerUp`, `useBomb` |
| Rendering | `draw`, `drawPlane`, `drawBossShip`, `drawClouds`, `spawnExplosion` |
| Main loop | `loop(now)` — `dt` is clamped to 0.05s; `requestAnimationFrame` drives everything |

## Controls (keep the on-screen hint in sync)

- **Keyboard:** Arrows / WASD move · Space fire · X or Shift bomb · P or Esc pause.
- **Mouse:** move to steer, click to fire.
- **Touch:** drag left zone to fly (virtual joystick), tap FIRE, tap BOMB.

The `#controlsHint` paragraph in the overlay documents these. If you change a binding, update that text too.

## Persistence

Stored in `localStorage` under the `skyfighter.*` prefix:

- `skyfighter.bestScore` — high score, written at game end.
- `skyfighter.muted` — `'1'` or `'0'`.
- `skyfighter.difficulty` — `easy`, `normal`, or `hard`.
- `skyfighter.reducedMotion` — `'1'` or `'0'`; defaults to the `prefers-reduced-motion` media query when unset.

Changing a key name or value format breaks existing players' saved data. Treat these as a public contract and migrate if you must change them.

## Accessibility

- Reduced-motion mode disables or softens screen shake, hit flashes, and the low-health vignette pulse. Any new motion effect should respect `reducedMotion`.
- Status messages go through `announce()` into the `#srLive` live region. Use it for significant state changes (stage start, game over, pause) rather than adding new live regions.
- Icon-only buttons (`#muteBtn`, `#motionBtn`, `#pauseBtn`) currently rely on `title` for their labels. If you add `aria-label` to them, keep it in step with the `title` text.

## Making changes

- Prefer small, targeted edits. Use the code map above to find the right section rather than reading the whole file.
- Gameplay tuning lives in the config constants (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `KILLS_PER_STAGE`, `THEMES`). Prefer changing those over hard-coding numbers in logic.
- Keep frame-rate independence: movement and timers should use `dt`, not frame counts.
- Respect the `quality` level when adding expensive draw calls (particles, glows, gradients).
- Mobile matters: the layout uses `touch-action: none` and safe-area insets. Check touch controls when changing HUD or overlay layout.

## Verification

No automated tests exist. For gameplay or UI changes:

1. Open the page in a browser (or use headless Chromium with Playwright, as in the existing commit history) and check the browser console for errors.
2. Exercise the affected path: start a game, fire, collide, trigger a bomb or power-up, reach a boss when relevant, and confirm pause/resume and game over.
3. Check the HUD at a narrow mobile viewport as well as desktop when layout is touched.

Report what was and was not verified.

## Git workflow

- Default development branch for this session: `claude/gifted-tesla-1pp0g9`. Push with `git push -u origin <branch>`.
- Write clear commit messages describing the gameplay or UI change, following the style of the existing commit history.
- Do not open pull requests unless the user explicitly asks for one.
