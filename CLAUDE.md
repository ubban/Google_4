# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a single-page browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. The whole game is one file, `index.html`, which contains the inline CSS, the markup, and one inline `<script>` (an IIFE). `README.md` is a one-line stub.

There is no build step, no package manager, no bundler, no test suite, and no external dependencies. Open `index.html` in a browser to play.

## Repository layout

```
index.html   # The entire game: <style> (~lines 10-361), markup (~362-421), <script> (~422-end)
README.md    # Title only
CLAUDE.md    # This file
```

## Working on the code

- **Edit `index.html` directly.** Keep everything in that one file unless the user asks for a split.
- **Verify by running it.** There are no automated tests or linters. Load `index.html` in a browser (or via a static server, e.g. `python3 -m http.server`) and exercise the change. For UI or gameplay changes, check the affected screen or behavior in a real browser before reporting success.
- **Keep it dependency-free.** Do not add libraries, CDN links, or a build toolchain without an explicit request.
- **Preserve the IIFE scope.** Game state and helpers live inside `(function () { ... })()`; don't leak globals.
- **Respect the canvas coordinate system.** The logical play field is `BASE_W = 480`, `BASE_H = 720` (see `resize()`); the canvas is scaled to fit the viewport.

## Architecture of the game script

All of the following live inside the single IIFE in `index.html`:

- **Config tables** (top of script): `DIFFICULTIES` (spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six sky palettes, one per stage cycle), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), and `BOSSES` (six boss definitions with names, colors, HP multipliers).
- **Persistence**: `localStorage` keys prefixed `skyfighter.` — `bestScore`, `muted`, `difficulty`, `reducedMotion`. Changing a key name will reset players' saved values; treat renames as breaking.
- **Audio**: a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, `sfx.*`). Audio starts lazily on the first user interaction, as browsers require.
- **Input**: keyboard (`keys` map keyed by `e.code`), mouse/pointer steering and click-to-fire (`canvasPointFromEvent`), and touch (`joystickStart/Move/End`, FIRE and BOMB zones).
- **Game loop**: `update(dt)` for simulation, `draw()` for rendering, and `loop(now)` driven by `requestAnimationFrame`. Keep per-frame allocations low.
- **Weapons and power-ups**: `fireWeapon()` (weapon types `vulcan` and `laser`, levels 1–3); `applyPowerUp()` handles `life`, `bomb`, and `weapon` pickups.
- **Enemies and bosses**: `spawnEnemy()`, `spawnBoss()`, and a set of boss attack patterns in `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring). `updateBoss()` and `killBoss()` drive them.
- **Flow**: `resetGame()`, `loseLife()`, `endGame()`, `togglePause()`.
- **Accessibility**: `reducedMotion` toggle (disables screen shake and similar effects), and `announce()` writes to the `#srLive` ARIA live region for screen readers.
- **Perf**: `trackPerf(dt)` monitors frame timing.

## Controls (as documented in the in-game hint)

- Mouse: move to steer, click to fire
- Arrows / WASD: move; Space: fire
- X or Shift: bomb
- P or Esc: pause
- Mobile: drag left to fly, tap FIRE, tap BOMB

Keep the in-game `#controlsHint` text in sync with any control change.

## Conventions

- Plain ES2015+ JavaScript, `const`/`let`, arrow functions where used already. Match the surrounding style (2-space indent, single quotes in script).
- Name new config values in the existing tables rather than hard-coding magic numbers in the logic.
- Commit messages: short imperative subject line; describe the gameplay or UI effect in the body when it isn't obvious.

## Git

- Default branch is the one checked out at clone time; feature work for this session goes on `claude/gifted-tesla-y3p6ic`.
- Only push when asked, and never force-push shared history.
