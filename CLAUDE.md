# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a single-page browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up.

- The entire game lives in one file, `index.html` (~1,670 lines): HTML markup, an inline `<style>` block (lines ~10–359), and one inline `<script>` block (lines ~422–1667).
- `README.md` contains only the title. Treat it as a placeholder.
- There is **no** `package.json`, bundler, framework, test suite, linter, or build step. No external assets: graphics are drawn on a `<canvas>` 2D context and audio is synthesized with the WebAudio API.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`). Nothing needs to be installed.

## Verifying changes

No automated tests exist. For changes to game logic, rendering, or input:

1. Load `index.html` in a browser and start a game from the title overlay.
2. Exercise the changed path (movement, firing, bombs, pause, stage transitions, boss fight, game over) on the default **Normal** difficulty, and at least one other difficulty if the change touches difficulty values.
3. Check the console for errors. The `<script>` runs at load time, so a syntax error breaks the whole game.
4. If the change is visual or layout-related, check at a phone-sized viewport as well as desktop. Touch controls only appear on touch-capable devices.

Use a headless browser (such as the pre-installed Playwright Chromium) when you need to verify behavior without a display.

## Code map (inside the `<script>` block)

Top-level sections, in file order. Use these comment headers and names to navigate:

- **Config constants**: `STORAGE_*` keys (localStorage), `DIFFICULTIES` (spawn rates, enemy speed, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six stage palettes, cycled by stage), `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), `BOSSES` (six boss designs, cycled by stage), `BASE_W` × `BASE_H` (480 × 720 logical play area).
- **Adaptive performance**: `quality` (0 full / 1 medium / 2 low) is driven by `trackPerf(dt)` from recent frame times. Particle counts and glow scale with it.
- **Audio**: `ensureAudio()`, `beep()`, `noiseBurst()`, and the `sfx` table. Audio is created lazily on the first user gesture, as browsers require.
- **HUD and feedback**: `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`.
- **Canvas sizing**: `resize()` scales the logical 480×720 canvas to fit the window (capped at 1.6×).
- **Input**: keyboard (`keys` map keyed by `e.code`), mouse steering (`mouseTarget`), and touch joystick plus FIRE/BOMB buttons.
- **Game state**: globals such as `player`, `bullets`, `enemies`, `enemyBullets`, `powerUps`, `boss`, `score`, `lives`, `bombCount`, plus `running`, `paused`, `gameOver`.
- **Weapons and combat**: `fireWeapon()` (weapon `vulcan` or `laser`, power level 1–3), `useBomb()`, `addScore()` with a combo multiplier that `breakChain()` resets, `applyPowerUp()`.
- **Boss**: `spawnBoss()`, `BOSS_PATTERNS` (attack patterns per boss, selected by `(stage - 1) % BOSSES.length`), `updateBoss()`, `killBoss()`.
- **Loop and state transitions**: `update(dt)`, `draw()`, `loop(now)` (the `requestAnimationFrame` loop), `loseLife()`, `endGame()`, `togglePause()`.

## Controls (keep the in-game hint in sync)

- Keyboard: arrows or WASD move, Space fires, X or Shift drops a bomb, P or Escape pauses.
- Mouse: pointer steers the plane while over the canvas; click fires.
- Touch: drag left to fly, FIRE and BOMB buttons on the right.

The on-screen hint is `#controlsHint` in the HTML. If you change a binding, update that text too.

## Persisted state

Stored in `localStorage` under keys prefixed `skyfighter.`:

- `skyfighter.bestScore`: all-time best score
- `skyfighter.muted`: sound mute flag (`'1'` = muted)
- `skyfighter.difficulty`: `easy`, `normal`, or `hard`
- `skyfighter.reducedMotion`: reduced-motion override (defaults to the OS `prefers-reduced-motion` setting)

Reads and writes must tolerate storage being unavailable (private windows, blocked site data). Don't make the game depend on them to start.

## Conventions and cautions

- **Keep it a single file.** Don't split the game into modules, add a build step, or pull in external libraries or CDN scripts without an explicit request. The no-dependency, open-and-play design is intentional.
- **Preserve the file's style:** 2-space indentation, `const`/`let` declarations, arrow functions for callbacks, and the `// ---------- Section ----------` banner comments.
- **Logic is frame-rate independent by convention:** movement and timers multiply by `dt` (seconds). Keep new timers and speeds in that form.
- **Tuning values are data-driven.** Prefer adjusting the `DIFFICULTIES`, `ENEMY_TYPES`, and `BOSSES` tables over hard-coding numbers in logic.
- **Accessibility:** respect `reducedMotion` for any new screen shake, flashes, or pulsing effects, and keep `#srLive` announcements for important state changes.
- **Don't add files** (tests, docs, configs) unless asked. Changes should land in `index.html` unless there's a clear reason otherwise.

## Git

- Development branch for this session: `claude/gifted-tesla-hriyym`. Push there; don't push to other branches without permission.
- Don't open pull requests unless explicitly asked.
