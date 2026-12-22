# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a Raiden-style vertical shoot-em-up built as a single-file HTML5 canvas game.

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–361), and one inline IIFE script (`<script>`, ~line 422 onward). There is no build step, no bundler, no package manager, and no test suite.
- `README.md` — a one-line placeholder. Keep it accurate if you change how the project is run.

To run the game, open `index.html` in a browser (or serve the directory with any static server).

## Working conventions

- **Keep it single-file.** Unless the user asks otherwise, add new code to `index.html`. Do not introduce a build system, frameworks, or external dependencies.
- **Preserve the IIFE scope.** All game code lives inside `(function () { 'use strict'; ... })()`. Don't leak globals; expose nothing on `window` unless needed.
- **Verify in a browser.** There are no automated tests. For gameplay or visual changes, load the page in a real browser and exercise the change (start, fire, bomb, pause, stage transition, boss fight, game over) before reporting it done.
- **Minimal diffs.** Edit the relevant section rather than reformatting unrelated code. The file uses 2-space indentation and single quotes in JS.

## Code map (`index.html` script)

Roughly in order of appearance:

| Area | Key identifiers |
| --- | --- |
| DOM refs | `canvas`, `overlay`, `startBtn`, HUD elements (`scoreEl`, `heartsEl`, `bombsEl`, …) |
| Persistence keys | `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (all `localStorage`, prefixed `skyfighter.`) |
| Adaptive quality | `quality`, `trackPerf()` — drops effect quality when frame time is high |
| Difficulty | `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rate, enemy speed, enemy fire chance, starting lives, bombs, boss HP multiplier |
| Stages | `KILLS_PER_STAGE` (18), `THEMES` (background palettes cycled per stage) |
| Enemies / bosses | `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (cycled per boss fight), `BOSS_PATTERNS` (bullet patterns) |
| Audio | `ensureAudio()`, `beep()`, `noiseBurst()`, `sfx.*`, `EXPLODE_SFX` — Web Audio, muted via `muted` |
| Input | `keys` (keyboard), joystick + `fireBtn` / `bombBtn` (touch), `mouseActive` (mouse steering) |
| Game state | `resetGame()`, `update(dt)`, `draw()`, `loop(now)` (requestAnimationFrame, `dt` clamped to 0.05s) |
| Weapons & power-ups | `fireWeapon()`, `applyPowerUp()`, `maybeSpawnPowerUp()`, weapon levels 1–3 (Vulcan / Laser) |
| Scoring | `addScore()` with kill-chain multiplier; `breakChain()` resets it |
| Lifecycle | `loseLife()`, `killBoss()`, `endGame()`, `togglePause()` |

### Controls (as implemented)

- Keyboard: Arrows/WASD move, Space fire, X or Shift bomb, P or Esc pause.
- Mouse: move to steer, click to fire.
- Touch: drag left zone to fly, tap FIRE, tap BOMB.

Keep the in-game `#controlsHint` text in sync if controls change.

### Persistence

Best score, mute, difficulty, and reduced-motion preference are stored in `localStorage` under the `skyfighter.*` keys. Every storage access is currently unguarded; if you add more, consider wrapping them in try/catch, since storage can be unavailable in private or sandboxed contexts.

### Accessibility

- Screen-reader announcements go through `announce()` into the `#srLive` live region.
- A reduced-motion toggle (`#motionBtn`) disables screen shake, flashes, and the low-health pulse; it defaults to the OS `prefers-reduced-motion` setting.
- Keep new HUD changes announced or visible without relying on color alone.

## Git and branches

- Development branch for this task: `claude/gifted-tesla-x9sl0w`. Push there; don't push to `main` without explicit permission.
- Don't open pull requests unless the user explicitly asks.
- Don't commit secrets or local settings files.
