# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs as a single self-contained page: `index.html` holds all markup, CSS, and JavaScript. There is no build step, no bundler, no package manager, and no test suite.

Files:

- `index.html` — the entire game (about 1,600 lines): HTML, a `<style>` block, and one `<script>` IIFE.
- `README.md` — a stub title only.
- `CLAUDE.md` — this file.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no tests, linters, or build commands. Verify changes by loading the page and playing: check keyboard, touch, and mouse input; the HUD; the pause overlay; and the game-over flow.
- For UI or gameplay changes, run the page in a browser (Playwright is available in cloud sessions) and confirm the behavior before reporting success.

## Code structure (`index.html`)

The script is one `(function () { 'use strict'; ... })()` closure. Everything is module-private; nothing is exported to `window`. Keep new code inside that closure.

Major sections, in file order:

1. **DOM references** — `const` lookups by id at the top of the script (`canvas`, `overlay`, `hudEls`, touch controls, boss bar, etc.). Add new element references here.
2. **Persistence keys** — `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`. All use the `skyfighter.*` prefix in `localStorage`.
3. **Adaptive quality** — `trackPerf()` samples frame time and steps a `quality` level (0 full, 1 medium, 2 low) to reduce effects on slow devices.
4. **Tuning tables** —
   - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rate, enemy speed, enemy fire chance, starting `lives`, starting `bombs`, and `bossHpMul`.
   - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
   - `THEMES`: six sky palettes, one per stage, cycled by stage number.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP, stage 2+).
   - `BOSSES`: six bosses (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN), each with colors and an `hpMul`.
5. **Audio** — `ensureAudio()` lazily creates the `AudioContext`; `beep()` and `noiseBurst()` synthesize all sound effects. There are no audio asset files.
6. **Input** — keyboard (`keys` map keyed by `e.code`), a virtual joystick and fire/bomb buttons for touch, and mouse-follow on the canvas.
7. **Game state and loop** — `resetGame()` initializes state; `update(dt)` advances the simulation; `draw*` functions render. `togglePause()` handles pause.
8. **Weapons and bombs** — `fireWeapon()` (vulcan and laser, each with power levels 1–3); `useBomb()` clears the screen and damages bosses.
9. **Bosses** — `spawnBoss()`, `updateBoss()`, and `BOSS_PATTERNS`, a list of bullet-pattern functions (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`).
10. **Power-ups** — `maybeSpawnPowerUp()` drops `life`, `bomb`, or `weapon` pickups; `applyPowerUp()` applies them.

### Conventions used in the file

- Time-based movement uses `dt` (seconds) in `update()`. Some enemy motion uses `dt * 60` to keep older per-frame values. Preserve this when editing.
- Entities are plain objects in arrays (`bullets`, `enemyBullets`, `enemies`, `powerUps`, and so on) with `x`, `y`, `w`, `h`. Collision uses `rectsOverlap(a, b)`.
- Visual feedback goes through small helpers: `flashHit()`, `flashBomb()`, `screenShake()`, `showComboPop()`, `showStageBanner()`, `spawnExplosion()`.
- Screen-reader updates go through `announce(text)`, which writes to the `#srLive` live region.
- Respect reduced motion: check the `reducedMotion` flag before adding screen shake, flashes, or heavy animation.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | Arrow keys or WASD | Left-side joystick |
| Fire | Hold Space | Hold the Fire button |
| Bomb | X or Shift | Bomb button (tap) |
| Pause | P or Escape | Pause button (⏸) |
| Steer | Mouse move over the canvas | — |
| Fire (mouse) | Hold mouse button on the canvas | — |

The in-game hint (`#controlsHint`) lists these same controls; keep the two in sync when changing input.

## Persistence

Stored in `localStorage`:

- `skyfighter.bestScore` — high score.
- `skyfighter.muted` — `'1'` when sound is muted.
- `skyfighter.difficulty` — `easy`, `normal`, or `hard` (default `normal`).
- `skyfighter.reducedMotion` — `'1'` or `'0'`. If unset, the `prefers-reduced-motion` media query decides.

Changing a key name or value format breaks saved player data. Migrate or read old values if you must change one.

## Editing guidelines

- Keep the single-file structure. Do not split out a build system, framework, or external dependency without an explicit request.
- Do not add external network requests, CDNs, or third-party assets. The page is self-contained.
- Keep the page working at its base size (480×720) and when resized. Touch controls must stay usable on mobile.
- Keep the `touch-action: none` and `user-select: none` behavior on the game elements. Dragging or selecting must not interfere with play.
- When you change tuning values, update the matching table in `DIFFICULTIES` / `ENEMY_TYPES` / `BOSSES` rather than hard-coding numbers in the update loop.
- Sound effects and visuals are generated in code. Do not introduce binary assets without a reason.

## Git

- Development branch for this work: `claude/gifted-tesla-7unoyx`. Push there unless told otherwise.
- Commit messages describe the change in the imperative mood, as in the existing history (for example, "Add Sky Fighter: ...").
