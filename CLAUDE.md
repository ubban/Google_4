# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs entirely in the browser as a single HTML5 canvas page. The whole game lives in `index.html`: markup, CSS, and JavaScript. `README.md` is a placeholder and contains no setup instructions.

There is no build system, package manager, test suite, or linter. Do not add one unless asked.

## Repository layout

- `index.html`: the complete game (~1,670 lines).
  - Lines ~10–362: inline `<style>`, including the glassmorphic overlay card, pill-style HUD, and `prefers-reduced-motion` overrides.
  - Lines ~363–421: DOM (HUD, boss bar, stage banner, top-bar buttons, touch controls, start/pause overlay).
  - Lines ~422 onward: one IIFE with `'use strict'` containing all game code.
- `README.md`: placeholder.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server.
- For a quick check in a headless browser, load the file with Playwright (Chromium is preinstalled in the cloud environment) and drive it with keyboard input. Take screenshots at 2× scale when you need to look at the visuals.
- Verify changes by playing them. There are no automated tests.

## Game architecture (inside the IIFE)

- **Constants**: `BASE_W = 480`, `BASE_H = 720` define the logical canvas size. `resize()` scales the canvas to fit the viewport. `KILLS_PER_STAGE = 18` sets the stage pacing.
- **Difficulty**: `DIFFICULTIES` (`easy` / `normal` / `hard`) controls spawn rate, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier.
- **Content tables**: `THEMES` (six sky palettes cycled by stage), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), and `BOSSES` (six bosses, each with a `hpMul`).
- **Player**: a single `player` object. `player.weapon` is `'vulcan'` or `'laser'`, and `player.level` is the weapon power level. Weapon power-ups toggle the weapon type; `applyPowerUp` handles all power-up types.
- **Boss patterns**: `BOSS_PATTERNS` is a list of bullet-pattern functions (radial, aimed spread, columns, spiral, cross, homing, double ring). `updateBoss` and `killBoss` manage boss phases.
- **Main loop**: `update(dt)` runs game logic and `draw()` renders each frame. `loop(now)` is the `requestAnimationFrame` driver.
- **Audio**: Web Audio synthesis (`beep`, `noiseBurst`) created lazily by `ensureAudio()`. No audio files.
- **Accessibility**: `announce()` writes to the `#srLive` live region. Reduced motion (`body.reduced-motion`) disables screen shake, hit flashes, and pulses.

## Controls

- **Keyboard**: Arrows or WASD move, Space fires, X or Shift drops a bomb, P or Esc pauses.
- **Mouse**: move to steer, click or hold to fire.
- **Touch**: drag on the left zone to fly (virtual joystick), tap FIRE, tap BOMB. Touch controls appear only on touch devices.

## Persistence

`localStorage` keys, all prefixed `skyfighter.`:

| Key | Value |
| --- | --- |
| `skyfighter.bestScore` | Best score (number) |
| `skyfighter.muted` | `'1'` or `'0'` |
| `skyfighter.difficulty` | `easy`, `normal`, or `hard` |
| `skyfighter.reducedMotion` | `'1'` or `'0'`; if unset, follows `prefers-reduced-motion` |

Every storage access should stay wrapped so the game still works when storage is unavailable (private windows, blocked site data). If you add a key, use the same prefix.

## Conventions

- Keep the game as a single self-contained file unless the user asks for a restructure. Do not introduce external dependencies, CDN scripts, or a bundler.
- Keep new code inside the existing IIFE and follow its style: `const` by default, arrow functions for callbacks, two-space indentation, single quotes in JS.
- Use the existing `STORAGE_*` constants and `announce()` for new state and user-visible changes.
- Preserve mobile layout: the canvas is scaled, and the touch controls must not overlap the playfield in portrait.
- Respect the reduced-motion setting for any new screen-shake, flash, or animation effect.
- Commit messages should be short and imperative. Describe what changed and why.

## Git

- Development branch for this repo: `claude/gifted-tesla-rh9vmt`. Push there with `git push -u origin <branch>`.
- Do not open a pull request unless the user explicitly asks for one.
