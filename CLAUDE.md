# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` contains **Sky Fighter**, a Raiden-style vertical shoot-em-up game
that runs in the browser as a single-page HTML5 canvas app.

Files:

- `index.html` — the entire game: markup, CSS (`<style>`, ~lines 10–359), and
  JavaScript (`<script>`, ~lines 422–1667). There is no bundler, package.json,
  or external asset.
- `README.md` — one-line title stub.
- `CLAUDE.md` — this file.

There is no build step, no test suite, no linter, and no dependencies. To run
the game, open `index.html` in a browser (or serve the directory with any
static server).

## Layout of `index.html`

- **Markup** (~lines 362–420): `#container` holds the `<canvas id="gameCanvas">`,
  the HUD (`#hud`: score, best, multiplier, weapon, hearts, bombs), the boss
  bar (`#bossBarWrap`), combo/stage popups, the top-right icon buttons
  (`#muteBtn`, `#motionBtn`, `#pauseBtn`), touch controls (`#touchControls`),
  and the start/pause overlay (`#overlay`, `#startBtn`, `#diffRow`).
- **Script** is one IIFE with `'use strict'`. Nothing is exported to `window`;
  keep new code inside the IIFE.
- Logical play field is `BASE_W = 480` × `BASE_H = 720`; `resize()` scales the
  canvas to fit the viewport.

Major sections inside the script, in order:

1. DOM lookups and `STORAGE_*` keys.
2. Adaptive performance (`trackPerf`) — drops render `quality` (0/1/2) when the
   average frame time is too slow.
3. Tunables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (sky palettes per
   stage), `ENEMY_TYPES`, `BOSSES` (boss designs and HP multipliers).
4. Audio: `ensureAudio`, `beep`, `noiseBurst`, and the `sfx` table. Audio is
   created lazily on the first user gesture.
5. HUD and feedback helpers: hearts, bombs, combo pop, stage banner, screen
   shake, screen flash.
6. Input: keyboard (`keys`), virtual joystick and fire/bomb buttons (touch),
   mouse steering and click-to-fire.
7. Game state: `resetGame`, `update(dt)`, spawning (`spawnEnemy`, `spawnBoss`,
   `maybeSpawnPowerUp`), weapons (`fireWeapon`, `applyPowerUp`), `useBomb`,
   scoring (`addScore`, `breakChain`), `loseLife`, `endGame`, `togglePause`.
8. Boss fight: `BOSS_PATTERNS[designIndex]` is an array of attack functions
   cycled per boss; `updateBoss`, `killBoss`. Attack helpers are `fireRadial`,
   `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`,
   `fireHomingSeeded`, `fireDoubleRing`.
9. Rendering: `draw()` with `drawPlane`, `drawBossShip`, `drawClouds`, and the
   parallax/sun/vignette effects.
10. Main loop: `loop(now)` clamps `dt` to 0.05 s, calls `trackPerf`, then
    `update` and `draw` while running and not paused. Start is wired to
    `startBtn`.

## Conventions

- **Single file.** Keep game code in `index.html` unless the user asks for a
  split. Do not add a build system or dependencies without being asked.
- **Stay inside the IIFE.** No new globals.
- **Frame-rate independence.** Movement and timers multiply by `dt` (seconds).
  Some older timers use frame-based units (e.g. `telegraph -= dt * 60`,
  `attackTimer = 85`); match the surrounding code when editing.
- **Persistence** uses `localStorage` with the `skyfighter.*` keys
  (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Read them defensively
  (`Number(...) || 0`, `=== '1'`). Changing a key name resets player data —
  don't rename without a migration reason.
- **Accessibility.** `prefers-reduced-motion` seeds the reduced-motion setting,
  which gates screen shake, flash, and vignette pulse. New motion effects
  should respect `reducedMotion` / `document.body.classList` `reduced-motion`.
  Announcements for screen readers go through `announce()` into `#srLive`.
- **Tunables live in tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`,
  `THEMES`, `BOSS_PATTERNS`). Prefer adjusting those over hard-coding numbers
  in logic.
- **Controls** are documented in the in-game hint (`#controlsHint`). If you
  change key bindings, update that text too.
- Keep the existing style: 2-space indent, single quotes in JS, short
  comment headers (`// ---------- Section ----------`) between sections.

## Verifying changes

No automated tests exist. For gameplay or rendering changes:

1. Open `index.html` in a browser (or use the `run` skill / Playwright
   against a local static server) and check the start overlay, a full run,
   pause/resume, game over, and the best-score update.
2. Check both desktop (keyboard/mouse) and touch layouts when touching input
   or HUD code.
3. Check the browser console for errors.

## Git

- Development branch for this repo is `claude/gifted-tesla-mym7lu`. Do not
  push to other branches without explicit permission.
- Commit only when asked. Keep commit messages descriptive of the gameplay or
  code change.
