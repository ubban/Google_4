# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A small static web game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up.
The whole game is a single self-contained file, `index.html` (~1,670 lines):
inline `<style>`, markup, and one inline `<script>` wrapped in an IIFE with
`'use strict'`. There is no build step, no bundler, no package manager, no
test suite, and no external dependencies or CDN links.

Other files:

- `README.md` — a one-line placeholder. Not documentation.
- `.git/` — the repo. Work is on branch `claude/gifted-tesla-5lsdef`.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any
  static server (for example `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by
  playing the game in a browser. For layout or visual changes, take a
  screenshot at a desktop size and at a phone-sized viewport (touch controls
  only appear on touch-capable devices).
- Check the browser console for errors after any change to the script.

## Code layout (inside `index.html`)

Everything lives in the single IIFE in the inline `<script>`. Main sections,
in rough file order:

- **DOM references and storage keys** — `STORAGE_BEST`, `STORAGE_MUTE`,
  `STORAGE_DIFF`, `STORAGE_REDUCED` are the `localStorage` keys, all prefixed
  `skyfighter.`.
- **Adaptive performance** — `trackPerf` watches frame time and bumps a
  `quality` level (0 full, 1 medium, 2 low).
- **Tuning constants** — `DIFFICULTIES` (spawn rate, enemy speed, enemy fire
  chance, lives, bombs, boss HP multiplier for easy/normal/hard),
  `KILLS_PER_STAGE` (18), `THEMES` (six background palettes, one per stage),
  `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses in order:
  VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN).
- **Audio** — `ensureAudio`, `beep`, `noiseBurst`, and a named `sfx` table.
  Audio is created lazily on first user gesture; keep it that way to satisfy
  browser autoplay rules.
- **HUD and effects** — `renderHearts`, `renderBombs`, `showComboPop`,
  `showStageBanner`, `screenShake`, `flashHit`, `flashBomb`.
- **Input** — keyboard listeners on `window`, a virtual joystick and fire/bomb
  buttons for touch, and mouse handling on the canvas.
- **Game state and flow** — `resetGame`, `update(dt)`, `draw()`, `endGame`,
  `togglePause`, and `loop(now)` driving `requestAnimationFrame`. `dt` is
  clamped to 0.05 s.
- **Weapons and power-ups** — `fireWeapon` (vulcan and laser, three levels
  each), `applyPowerUp` (life, bomb, weapon upgrade), `maybeSpawnPowerUp`.
- **Bosses** — `spawnBoss`, `updateBoss`, `killBoss`, and `BOSS_PATTERNS`
  (radial, aimed spread, columns, spiral, cross, homing, double ring).

Canvas is a fixed 480×720 logical size (`BASE_W`, `BASE_H`), scaled to fit the
window by `resize()` with a cap of 1.6×.

## Controls

- Move: arrow keys or WASD; drag the joystick on touch devices.
- Fire: hold Space (or the fire button / mouse button).
- Bomb: X or either Shift (or the bomb button).
- Pause: P or Escape.
- Mute and reduced-motion toggles are in the UI; difficulty is chosen on the
  start screen.

## Persistence

The only persisted state is in `localStorage`: best score, mute flag,
difficulty, and reduced-motion preference. Keys are listed above. Don't
rename these keys without a migration, or players lose their saved values.

## Conventions

- Keep it a single file and dependency-free unless the user asks otherwise.
  No frameworks, no build step, no network calls.
- Match the existing style: 2-space indent, `const`/`let`, arrow functions for
  callbacks, and the `// ---------- Section ----------` comment banners.
- Game numbers (spawn rates, HP, speeds, score values) live in the constant
  tables near the top of the script. Prefer changing those over hard-coding
  new literals in the update loop.
- Preserve accessibility hooks: the `srLive` live region is used via
  `announce()` for screen-reader messages, and `prefers-reduced-motion`
  should keep disabling or softening screen shake and flashes.
- Keep touch and keyboard input paths in parity when adding a new action.

## Git

- Develop on `claude/gifted-tesla-5lsdef` and push there. Don't push to other
  branches without explicit permission.
- Don't open a pull request unless the user asks for one.
- Commit messages: short imperative subject line describing the change.
