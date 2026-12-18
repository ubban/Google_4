# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs entirely in the browser as a single file: `index.html`.

- Inline `<style>` for the UI, a `<canvas id="gameCanvas">` for rendering, and one inline `<script>` (an IIFE) for all game logic.
- No build step, no bundler, no package manager, no dependencies. Open the file in a browser to run it.
- `README.md` is a placeholder and contains no setup instructions.

## Repository layout

```
index.html   # The entire game: markup, CSS, and JS
README.md    # Minimal placeholder
CLAUDE.md    # This file
```

## Running and testing

- **Run:** open `index.html` directly in a browser, or serve the directory with any static file server (for example, `python3 -m http.server` and visit `http://localhost:8000`).
- **Build / lint / test:** none exist. There is no test suite. Verify changes by playing the game in a browser, or with a headless browser such as Playwright if you need automated checks.
- When changing game logic, check at least: a normal play-through, a life loss, a bomb use, a stage transition (every 18 kills), and a boss fight.

## Code structure inside `index.html`

The script is organized by these sections (roughly in file order):

- **Constants:** `DIFFICULTIES`, `KILLS_PER_STAGE` (18), `THEMES` (one per stage, cycling), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (cycled per stage), `BASE_W` / `BASE_H` (480 x 720 logical resolution).
- **Persistence:** `localStorage` keys are prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every read and write should tolerate storage being unavailable.
- **Audio:** WebAudio synthesis only (`beep`, `noiseBurst`, `ensureAudio`). No audio files are loaded.
- **Accessibility:** a live region (`srLive`) is used via `announce()` for screen-reader messages. Respect the `prefers-reduced-motion` media query and the in-game reduced-motion toggle.
- **Adaptive quality:** `trackPerf()` lowers visual quality (`quality` 0 to 2) when frame time is consistently high.
- **Input:** keyboard (`keys[]` map), mouse/pointer steering and click-to-fire via `canvasPointFromEvent`, and a touch joystick plus on-screen FIRE and BOMB buttons.
- **Game state and loop:** `resetGame()`, `update(dt)`, `draw()`, and `loop(now)`. Entities are plain objects in arrays, collided with `rectsOverlap`.
- **Weapons and power-ups:** `fireWeapon()` (Vulcan and Laser, each with 3 levels), `applyPowerUp()`, `maybeSpawnPowerUp()`.
- **Bosses:** `spawnBoss()`, `updateBoss()`, `killBoss()`, and the `BOSS_PATTERNS` array of bullet-pattern functions.
- **Scoring:** `addScore()` with a kill-chain multiplier that `breakChain()` resets.
- **Lives, bombs, and end state:** `loseLife()`, `useBomb()`, `endGame()`, `togglePause()`.

### Controls (keep docs and the on-screen hint in sync)

- Mouse: move to steer, click to fire.
- Arrows or WASD: move. Space: fire.
- X or Shift: bomb. P or Esc: pause.
- Mobile: drag on the left to fly, tap FIRE, tap BOMB.

The controls hint is in the `#controlsHint` element near `index.html:417`. If you change a binding, update that text too.

### Difficulty

Three presets live in `DIFFICULTIES` (`easy`, `normal`, `hard`). Each sets spawn rate, enemy speed, enemy shot chance, starting lives, starting bombs, and a boss HP multiplier. Change balance there rather than in the spawn or update code.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Do not add a build system or dependencies without a clear request.
- Use the existing constants and tables for tuning values. Avoid new magic numbers in update or draw code.
- Keep the rendering and logic separate: `update()` and `draw()` should not mutate each other's concerns.
- Preserve the mobile touch layout and the `touch-action: none` behavior on the canvas.
- Match the existing style: 2-space indentation, single quotes in JS, semicolons, and `const` by default.
- Keep the UI text in sync with mechanics (HUD labels, controls hint, and stage banners).

## Git workflow

- Develop on the branch assigned for this session (currently `claude/gifted-tesla-hvn8ok`). Do not push to other branches without explicit permission.
- Do not create a pull request unless the user explicitly asks for one.
- Keep commit messages focused on what changed and why.
