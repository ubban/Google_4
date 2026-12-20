# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A small static web project. The only app is **Sky Fighter**, a Raiden-style vertical shoot-'em-up, implemented as a single self-contained file:

- `index.html` (~1,670 lines): inline `<style>`, markup, and one inline `<script>` wrapped in an IIFE with `'use strict'`.
- `README.md`: a placeholder title only.

There is no build step, no package manager, no bundler, no framework, and no test suite. Do not introduce any of these unless the user asks.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`). No install step is required.

## Code layout inside `index.html`

The script is organized by `// ---------- Section ----------` comments. Main areas, roughly in file order:

1. **Setup and DOM refs**: `canvas`, `ctx`, and element lookups by id.
2. **Config constants**: `STORAGE_*` keys, `DIFFICULTIES` (easy / normal / hard), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (name, colors, `hpMul`).
3. **Persistence**: best score, mute, difficulty, and reduced-motion preference via `localStorage`.
4. **Audio**: `ensureAudio()`, `beep()`, `noiseBurst()`, and the `sfx` table. Audio is created lazily on first user gesture.
5. **HUD and feedback**: hearts, bombs, combo pop, stage banner, screen shake, hit/bomb flashes.
6. **Layout and input**: `resize()` (fixed `BASE_W = 480`, `BASE_H = 720` logical size), keyboard handlers, touch joystick and fire/bomb buttons, mouse handlers on the canvas.
7. **Game state**: `resetGame()`, `update(dt)`, `loseLife()`, `endGame()`, `togglePause()`.
8. **Weapons and bullets**: `fireWeapon()` (vulcan with spread by level, laser), `useBomb()`, `applyPowerUp()`.
9. **Enemies and bosses**: `spawnEnemy()`, `spawnBoss()`, `BOSS_PATTERNS` (radial, spiral, cross, homing, etc.), `updateBoss()`, `killBoss()`.
10. **Rendering**: `drawPlane()`, `drawBossShip()`, `drawClouds()`, `draw()`.
11. **Main loop**: `loop(now)` uses `requestAnimationFrame`, clamps `dt` to 0.05 s, and only runs `update`/`draw` while the game is running and not paused.

## Controls (for reference when changing input code)

- Move: arrow keys / WASD-style keyboard, mouse on the canvas, or the on-screen joystick on touch devices.
- Fire: Space (held), or the fire button.
- Bomb: `X` or Shift, or the bomb button.
- Pause: `P` or Escape.

Keyboard state is tracked by `e.code`, not `e.key`. Keep that convention.

## Conventions

- **Keep it one file.** Put new CSS in the existing `<style>` block and new JS in the existing IIFE unless there is a clear reason to split. Do not add external script or stylesheet dependencies without asking.
- **Keep the IIFE and `'use strict'`.** Avoid leaking globals.
- **Match the existing style:** 2-space indentation, single quotes in JS, `const` by default, `let` when reassigned, and the `// ---------- Section ----------` banners for new sections.
- **Balance and tuning live in constants.** Difficulty numbers, boss HP multipliers, enemy stats, and theme colors belong in the config tables above the game-state code, not scattered as magic numbers.
- **Persist only through the existing `STORAGE_*` keys.** Use a `skyfighter.` prefix for any new key. Wrap storage access so the game still works if `localStorage` throws (private browsing, blocked storage).
- **Respect reduced motion.** New screen effects should check the `reducedMotion` flag, as `screenShake` and the flash effects already do.
- **Keep touch and keyboard parity.** Any new action needs a keyboard binding and a touch/mouse path, or a clear reason it cannot have one.
- **Audio starts on gesture.** Call `ensureAudio()` from user-input paths rather than creating an `AudioContext` on load.

## Verifying changes

There are no automated tests or linters configured. To verify:

1. Open `index.html` in a browser (or serve it) and check the console for errors.
2. Play through at least one stage, including a boss, and check that HUD values, score, and lives update correctly.
3. For touch changes, check the layout at a phone-sized viewport.
4. For input changes, check both keyboard and pointer/touch.

If you add a test or lint setup, document the command here.

## Git workflow

- Develop on the branch assigned to the session (currently `claude/gifted-tesla-rperqk`). Do not push to `main` without explicit permission.
- Do not create pull requests unless the user asks for one.
- Keep commits focused. Write messages that say what changed and why.
