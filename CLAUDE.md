# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small, single-file web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up built as a self-contained HTML5 canvas game.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, CSS (`<style>`), and JavaScript (`<script>`) in one file (~1,670 lines). |
| `README.md` | Placeholder one-liner. Not documentation. |
| `CLAUDE.md` | This file. |

There is no build step, package manager, bundler, test suite, or linter. No external assets are loaded; audio is synthesized with the WebAudio API.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`). Nothing needs to be installed.

## Architecture of `index.html`

The game script is a single IIFE (`(function () { 'use strict'; ... })();`) with no globals. Major sections, in file order:

1. **DOM references**: `const` lookups for every element id used by the HUD, overlay, touch controls, and boss bar. Element ids are load-bearing; renaming one in the markup breaks the script silently.
2. **Persistence keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` in `localStorage`. Changing a key orphans existing player data.
3. **Adaptive performance**: `trackPerf` samples frame time and steps a `quality` level (0 full, 1 medium, 2 low) to reduce effects on slow devices.
4. **Tuning tables**:
   - `DIFFICULTIES`: spawn rate, enemy speed and fire chance, starting lives and bombs, boss HP multiplier.
   - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
   - `THEMES`: six sky palettes, cycled by stage.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaves), `tank` (4 HP, unlocks at stage 2).
   - `BOSSES`: six bosses, each with a name, palette, and HP multiplier.
   - `BOSS_PATTERNS`: bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring).
5. **Audio**: `ensureAudio`, `beep`, `noiseBurst`, and the `sfx` object. Audio is created lazily on the first user gesture, which browsers require.
6. **UI helpers**: hearts and bomb rendering, hit and bomb flashes, combo pop, stage banner, screen shake, mute and motion toggles, `announce` for screen readers (writes to `#srLive`).
7. **Layout and input**: `resize()` scales a `BASE_W × BASE_H` (480 × 720) logical canvas to the viewport. Keyboard, mouse, and touch handlers. A virtual joystick handles mobile movement.
8. **Game state**: `resetGame`, `update(dt)`, `fireWeapon`, `useBomb`, `applyPowerUp`, `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`.
9. **Rendering**: `draw()` and helpers (`drawPlane`, `drawBossShip`, `drawClouds`). Uses 2D canvas only.
10. **Main loop**: `loop(now)` clamps `dt` to 50 ms, then calls `update` and `draw` while running and not paused. It is started with `requestAnimationFrame`.

### Game rules worth knowing

- **Controls**: Arrows/WASD move, Space or hold to fire, X or Shift to bomb, P or Esc to pause. Mouse steers and clicks to fire. Touch uses a left-side drag joystick, plus FIRE and BOMB buttons.
- **Weapons**: `vulcan` and `laser`, each with three power levels. Power levels change the spread pattern in `fireWeapon`.
- **Power-ups** (`applyPowerUp`): `life`, `bomb`, `weapon`.
- **Kill chain**: `addScore` and `breakChain` drive the score multiplier (`#mult`), which is `1 + min(9, floor(chain / 5))`, so it caps at ×10.
- **Stages**: reaching `KILLS_PER_STAGE` kills spawns the stage's boss (`spawnBoss`, about 1.2 s later). Defeating it (`killBoss`) increments `stage`, which advances the wave and theme.
- **Bombs**: clear enemy bullets and damage bosses.

## Conventions

- **Keep it one file** unless the user asks for a split. The single-file layout is deliberate: it is easy to share and open.
- **Vanilla JS only.** Do not add frameworks, bundlers, or CDN dependencies without asking.
- **Keep the IIFE and `'use strict'`.** Do not leak new globals. Add new tuning values to the existing tables rather than hard-coding them in the update loop.
- **Preserve element ids and storage keys.** Both are referenced by string. Grep for any id before renaming it.
- **Respect reduced motion.** New visual effects should check `reducedMotion` and `quality`, as the existing ones do.
- **Touch and keyboard parity.** Any new player action needs a keyboard binding, a mouse or touch path, and an update to the `#controlsHint` text.
- **Accessibility.** Announce important state changes through `announce()`.
- **Comments** are section banners (`// ---------- Name ----------`). Keep that style.

## Verifying changes

There are no automated tests. Verify by:

1. Opening `index.html` in a browser and checking the console for errors.
2. Playing through at least one stage and one boss fight on the affected difficulty.
3. Checking the mobile layout (touch controls) when the change touches layout or input.
4. Toggling mute, motion, and difficulty to confirm persistence still works after a reload.

If a change touches the main loop, test pause, game over, and restart as well.

## Git

- Default working branch for automated sessions: `claude/gifted-tesla-eylk11`.
- Commit messages are imperative and descriptive, matching the existing history.
- Do not open a pull request unless explicitly asked.
