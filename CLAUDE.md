# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a single-page, Raiden-style vertical shoot-'em-up played in the browser on an HTML5 canvas. The entire game (markup, CSS, and JavaScript) lives in `index.html`. `README.md` is a placeholder and has no build or setup instructions.

There is no build step, package manager, test suite, linter, or server requirement. To run the game, open `index.html` in a browser, or serve the directory with any static file server.

## Repository layout

- `index.html` (~1,670 lines): the complete game.
  - Lines ~10–359: inline `<style>` (HUD, overlays, touch controls, responsive layout, reduced-motion styles).
  - Lines ~360–421: DOM markup (canvas `#gameCanvas`, HUD, overlay, touch controls, and the controls hint).
  - Lines ~422–1666: one inline `<script>` wrapped in an IIFE with `'use strict'`. Nothing is exported and nothing is global.
- `README.md`: placeholder.

## Architecture of the game script

The script is organized in sections marked by `// ---------- Name ----------` comments. Keep new code in the matching section.

- **DOM references**: all `getElementById` / `querySelectorAll` lookups are at the top of the IIFE.
- **Persistence**: `localStorage` keys, all prefixed `skyfighter.`:
  - `skyfighter.bestScore`
  - `skyfighter.muted`
  - `skyfighter.difficulty`
  - `skyfighter.reducedMotion`
  - Every read should tolerate missing or invalid values, as the existing `|| default` pattern does.
- **Tuning constants**:
  - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rate, enemy speed, enemy fire chance, starting `lives`, starting `bombs`, and `bossHpMul`.
  - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
  - `THEMES`: sky gradients, cloud and sun colors, and stage names. Themes cycle with stage.
  - `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`): size, HP, speed multiplier, colors, score, and the stage each type first appears on (`minStage`).
  - `BOSSES`: six bosses (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN) with colors and an `hpMul`.
  - `BOSS_PATTERNS`: bullet patterns (radial, aimed spread, columns, spiral, cross, homing, double ring), driven by `updateBoss`.
- **Audio**: `ensureAudio()` creates the AudioContext lazily on the first user gesture. Sound effects are defined in `sfx` and built from `beep()` and `noiseBurst()`. Stereo panning uses `panFor()`.
- **Adaptive quality**: `trackPerf()` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low) when the average frame time drifts out of range.
- **Input**: keyboard (`keys` map keyed by `e.code`), mouse (`canvasPointFromEvent`), and touch (virtual joystick, fire button, bomb button). Keyboard and joystick input take priority when active.
- **Game state**: `resetGame()` initializes the state, and `update(dt)` runs the per-frame simulation. `draw()` renders the frame. `loop(now)` drives both through `requestAnimationFrame`. `dt` is clamped to 0.05s.
- **Flow**: `startBtn`, `togglePause()` (P or Esc), `endGame()`, `loseLife()`, `killBoss()`, and `useBomb()` (X or Shift).

## Controls (from the in-game hint)

- Mouse: move to steer, click to fire.
- Arrows / WASD: move.
- Space: fire.
- X or Shift: bomb.
- P or Esc: pause.
- Touch: drag on the left to fly, tap FIRE, tap BOMB.

## Conventions

- Keep the whole game in `index.html` unless the user asks for a split. Do not add a build system, bundler, or framework without a request.
- Keep the IIFE and `'use strict'`. Do not leak globals.
- Use `const` and `let`, arrow functions for callbacks, and the existing naming style (camelCase functions, UPPER_SNAKE constants).
- Put tuning values in the existing constant tables rather than hardcoding them in logic.
- Respect `reducedMotion` for any new screen shake, flash, or particle effects. Respect `muted` for any new sound.
- Keep the layout working at phone width. The canvas is a fixed 480×720 logical size scaled by `resize()`.
- Keep the game playable with touch as well as keyboard and mouse. Any new control needs a touch path, or the hint text needs updating.
- Use the existing `announce()` helper for screen-reader text when adding significant events.

## Verifying changes

There is no automated test suite. To verify a change:

1. Open `index.html` in a browser, or serve the directory with a static server, and check the browser console for errors.
2. Play through start, pause/resume, bomb, a boss fight, game over, and restart.
3. Check the difficulty buttons, mute, and motion toggles, and confirm their values persist across reloads.
4. For layout changes, check a narrow phone viewport and a desktop viewport.

Headless browser checks (e.g., Playwright) are a reasonable way to automate step 1 and 2 when needed.

## Git

- Develop on the branch assigned to the session. Do not push to other branches without explicit permission.
- Commit messages should be short and describe the gameplay or code change.
