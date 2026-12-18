# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, single-page browser game: **Sky Fighter**, a Raiden-style
vertical shoot-'em-up rendered on an HTML5 `<canvas>`.

The whole app lives in one file, `index.html`:

- Inline `<style>` (HUD, glassmorphic overlay card, touch controls, animations).
- Inline `<canvas id="gameCanvas">` plus overlay/HUD markup.
- One inline `<script>` containing a single IIFE with all game logic.

`README.md` is a one-line placeholder. There is no `package.json`, bundler,
framework, test suite, linter, or CI configuration.

## Running and testing

- **Run:** open `index.html` directly in a modern browser. No server or install step is required.
- **Build:** none.
- **Tests:** none exist. Verify changes by playing the game in a browser (desktop keyboard and,
  if possible, a touch-sized viewport). For headless checks, Playwright with the pre-installed
  Chromium works; do not run `playwright install`.
- Keep the game runnable from `file://`. Do not add anything that requires a dev server or a
  fetch of local files.

## Code layout inside `index.html`

Roughly in source order inside the main IIFE:

1. **DOM references** (`canvas`, `overlay`, HUD elements, touch controls, boss bar).
2. **Storage keys** (`skyfighter.*` in `localStorage`): best score, mute, difficulty, reduced motion.
3. **Config tables:**
   - `DIFFICULTIES` (easy / normal / hard): spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier.
   - `KILLS_PER_STAGE`, `THEMES` (sky palettes per stage), `ENEMY_TYPES`, `BOSSES`.
   - `BOSS_PATTERNS` (bullet patterns, defined further down).
4. **Audio:** lazily created Web Audio context (`ensureAudio`), `beep`, `noiseBurst`, pan helpers.
5. **HUD and effects:** hearts, bombs, hit flash, combo pop, stage banner, screen shake.
6. **Input:** keyboard (`keys[e.code]`), mouse/pointer, and on-screen joystick/buttons for touch.
7. **Game state:** `resetGame()`, spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`),
   scoring (`addScore`, kill chain via `breakChain`), bombs (`useBomb`), weapons (`fireWeapon`).
8. **Update and draw:** `update(dt)`, `updateBoss(dt)`, `draw()`, `drawPlane`, `drawBossShip`, `drawClouds`.
9. **Loop:** `loop(now)` uses `requestAnimationFrame`. `dt` is clamped to 50 ms. `trackPerf`
   adjusts a `quality` level based on frame time.

### Controls (for reference when testing)

- Move: arrow keys or WASD. Fire: Space (hold). Bomb: X or Shift. Pause: P or Escape.
- Weapon power-ups (`applyPowerUp`) raise the weapon level 1 → 2 → 3. Picking one up at level 3 switches
  between `vulcan` and `laser` and resets the level to 1.

## Conventions

- Keep everything in `index.html` unless there is a clear reason to split. A split would break the
  "open the file and it works" property, so ask first.
- Plain ES2017+ JavaScript, no dependencies, no transpilation. Keep the IIFE and `'use strict'`.
- Use `const` by default; `let` only for state that changes.
- Name game-tuning values as data in the config tables rather than hard-coding them in logic.
- Persist only through the existing `skyfighter.*` `localStorage` keys, and wrap new storage access so
  the game still works when storage is unavailable (private windows, blocked site data).
- Respect accessibility settings already present: the reduced-motion toggle and
  `prefers-reduced-motion` should disable or soften screen shake, flashes and similar effects. New
  visual effects should honor the same flag.
- Keep the UI usable on phones: viewport meta, `touch-action: none` on the canvas, and safe-area insets.
- Keep the DOM announcements for screen readers (`announce()` / `srLive`) in sync with important
  state changes such as boss defeat and stage advance, remaining lives, game over, and the
  reduced-motion toggle.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-p5w857`).
- Commit with clear, imperative messages describing the gameplay or code change.
- Do not open a pull request unless explicitly asked.

## Guidelines for future changes

- Before adding a feature, check how it interacts with the existing systems: difficulty scaling,
  quality throttling in `trackPerf`, the kill-chain multiplier, and the boss/stage progression.
- When changing balance, edit the constants in `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, and the
  spawn logic rather than special-casing values in the update loop.
- After any change, play at least one full run on each difficulty level you touched and confirm there
  are no console errors (open the browser devtools console).
