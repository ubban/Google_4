# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in a single HTML file.

| File | Purpose |
| --- | --- |
| `index.html` | The whole game: inline CSS (`<style>`), markup, and one inline `<script>` IIFE (~1,670 lines total). |
| `README.md` | Placeholder title only. |

There is no build step, no package manager, no bundler, no test suite, and no linter configuration. Nothing needs to be installed.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests. Verify changes by loading the game in a browser and playing through the affected behavior.
- Check the game at phone width as well as desktop width. Touch controls only appear on touch-capable layouts, so test both input paths when touching input code.

## Architecture of `index.html`

Everything runs inside one `(function () { 'use strict'; ... })();` IIFE. Do not add globals; keep new code inside that scope.

Main sections, in source order:

1. **DOM references** – `const xxxEl = document.getElementById(...)` at the top of the script. Add new element lookups here.
2. **Persistence keys** – `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`, all under the `skyfighter.*` prefix. Storage is `localStorage` only.
3. **Audio** – `ensureAudio()`, `beep()`, `noiseBurst()`, and an `sfx` object of named sound effects (`shoot`, `laser`, `stageClear`, `uiClick`, ...). Audio is created lazily on first user gesture.
4. **Difficulty table** – `DIFFICULTIES` with `easy`, `normal`, and `hard`. Each entry sets `spawnBase`, `spawnMin`, `enemySpeed`, `enemyShootChance`, `lives`, `bombs`, and `bossHpMul`.
5. **Content tables** – `KILLS_PER_STAGE` (18), `THEMES` (sky gradients, cloud and sun colors, cycled per stage), `ENEMY_TYPES` (each with a `minStage` gate), and `BOSSES` (six designs, cycled by `(stage - 1) % BOSSES.length`).
6. **Input** – keyboard state in `keys[e.code]`, mouse steering and click-to-fire on the canvas, and touch joystick plus FIRE and BOMB buttons.
7. **Game state and loop** – `resetGame()`, `update(dt)`, `draw()`, and `loop(now)` driven by `requestAnimationFrame`. `update` is time-step based (`dt`); keep new movement and timers in that style.
8. **Weapons and bullets** – `fireWeapon()` implements two weapon types, `vulcan` (spread shot) and `laser` (piercing lanes). `player.level` (1 to 3) controls spread width and lane count. `fireDelay` depends on the weapon.
9. **Boss patterns** – `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, and `fireDoubleRing`, called from `updateBoss(dt)`.
10. **Drawing helpers** – `drawPlane`, `drawBossShip`, `drawClouds`. Rendering uses the 2D canvas context directly.
11. **Overlay and UI** – pause, game over, stage banner, combo pop, bomb and heart HUD, vignette and flash effects. Screen reader text goes through `announce()` into the `srLive` region.

### Game flow

- Start: the overlay's `startBtn` calls `ensureAudio()` and then `resetGame()`.
- Stages: after `KILLS_PER_STAGE` kills a boss warning shows and `spawnBoss()` runs about 1.2 s later. Killing the boss (`killBoss`) increments `stage` and resets `stageKills`.
- Lives and bombs come from the chosen difficulty. Hearts and bombs are rendered by `renderHearts` and `renderBombs`.
- Best score is saved to `localStorage` when a run ends (`endGame`).

### Controls (for reference when editing input)

- Keyboard: arrows or WASD to move, Space to fire, X or Shift to use a bomb, P or Esc to pause.
- Mouse: move to steer, click to fire.
- Touch: drag left side to fly, tap FIRE, tap BOMB.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not introduce a build step, framework, or npm dependency without an explicit request.
- Use plain ES2015+ JavaScript that runs in current evergreen browsers. Keep the `'use strict'` mode intact.
- Match the existing style: two-space indentation, `const` and `let` (no `var`), arrow functions for callbacks, and single quotes in JavaScript.
- Put tunable numbers in the existing tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `STAGE_THEMES`) rather than scattering magic numbers through the update and draw code.
- Respect the reduced-motion setting (`body.reduced-motion`, `reducedMotion`). Any new screen shake, flash, or animation should be disabled or softened when it is on.
- Keep accessibility hooks working: buttons need text labels, and important game events should go through `announce()`.
- Keep the mobile layout working. The page uses `touch-action: none` and fixed viewport settings on purpose; do not remove them.
- Storage access must tolerate failure (private mode, blocked storage). Prefer the existing helpers, or wrap new `localStorage` calls in `try`/`catch`.

## Git and workflow

- Default work branch for this session: `claude/gifted-tesla-9z5y7u`. Push there with `git push -u origin <branch>`.
- Commit messages should be short and imperative, in the style of the existing history (for example, "Add Sky Fighter: Raiden-style vertical shoot-em-up game").
- Do not open pull requests unless explicitly asked.
- Do not commit secrets or local settings files.

## Notes for future changes

- Spawn pacing ramps with `difficultyRamp = Math.floor(frame / 300) * 4`, clamped below by the difficulty's `spawnMin`. Adjust `DIFFICULTIES` and this ramp together when rebalancing.
- Boss HP is `Math.round((70 + stage * 35) * difficulty.bossHpMul * design.hpMul)`.
- When adding a new enemy type, set `minStage` so it appears at a sensible point in progression.
- When adding a new boss pattern, reuse the existing `fire*` helpers where possible and wire it into `updateBoss`.
