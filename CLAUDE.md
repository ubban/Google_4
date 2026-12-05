# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single-page HTML5 canvas game.

- `index.html` (~1,670 lines): the entire game. CSS is in one `<style>` block (~lines 10–362), markup follows, and all game logic lives in one inline `<script>` IIFE (starts ~line 422).
- `README.md`: a placeholder title plus a stray timestamp line. Not documentation of the game.

There is no build step, no bundler, no `package.json`, no test suite, and no linter configuration. Nothing needs installing.

## Running and verifying

- To run the game, open `index.html` in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser. Check at least: start, a stage transition, a boss fight, bomb use, life loss, game over, pause, and the difficulty and mute toggles.
- Test mobile layout and touch controls with a touch-capable viewport or device emulation. Touch controls appear only when `ontouchstart` or `maxTouchPoints` is present.

## Architecture of `index.html`

Keep the game in this single file unless the user asks for a split. The script is organized in sections marked by `// ---------- ... ----------` comments. Keep that convention when adding code.

Main pieces, in the order they appear:

1. **DOM references and constants.** `STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (background palettes per stage), `ENEMY_TYPES`, and `BOSSES`.
2. **Persistence.** `localStorage` keys are namespaced `skyfighter.*`: `bestScore`, `muted`, `difficulty`, `reducedMotion`. Every access must tolerate missing or blocked storage. Keep reads and writes simple and backward compatible.
3. **Adaptive quality.** `trackPerf` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low) to hold frame rate.
4. **Audio.** A lazily created `AudioContext` (`ensureAudio`) is started only from a user gesture. Sound effects are synthesized with `beep` and `noiseBurst`. Respect the `muted` flag.
5. **Input.** Keyboard handlers on `window`. Mouse steering glides the plane toward the pointer. Touch uses a virtual joystick (`moveZone`) plus fire and bomb buttons.
6. **Game state and loop.** `resetGame` initializes state. `update(dt)` advances the simulation, `draw()` renders, and `loop(now)` drives both. Game logic runs on `dt`, so keep it frame-rate independent.
7. **Weapons, power-ups, and bombs.** `fireWeapon`, `applyPowerUp`, and `useBomb`. The Vulcan/Laser system has 3 power levels.
8. **Bosses.** `spawnBoss`, `updateBoss`, `killBoss`, and a table of attack patterns in `BOSS_PATTERNS`.
9. **Lifecycle.** `loseLife`, `endGame`, `togglePause`. The best score is written to storage on a new high.

### Controls (keep README/UI text in sync if these change)

- Move: arrow keys or WASD. Mouse hover steers. Touch uses the joystick.
- Fire: Space (held), or the fire button on touch.
- Bomb: X or Shift, or the bomb button on touch.
- Pause: P or Escape.
- Mute, motion toggle, and difficulty are on the on-screen HUD.

## Conventions

- Plain JavaScript and CSS with no dependencies. Do not add libraries or a build pipeline without a request from the user.
- Keep the IIFE wrapper and `'use strict'`. Do not add globals.
- Use `const` and `let`, arrow functions for callbacks, and the existing two-space indentation.
- Keep the accessibility features working: the `srLive` announcements, the `prefers-reduced-motion` handling, and the `reduced-motion` body class.
- Keep mobile usable: a 16px side gutter, no horizontal page scroll, and `touch-action: none` on the game surface.
- When tuning balance, change the `DIFFICULTIES`, `ENEMY_TYPES`, or `BOSSES` constants rather than hardcoding numbers in the logic.

## Git

- Development branch: `claude/gifted-tesla-fycoqi`. Commit and push there. Do not push to other branches without permission.
- Do not open a pull request unless the user asks for one.
- Commit messages are short and imperative, in the style of the existing history (for example, "Add Sky Fighter: ...").

## Known gaps

- No tests, no linter, no CI.
- `README.md` says nothing useful about the project. Update it if the user wants real project docs.
