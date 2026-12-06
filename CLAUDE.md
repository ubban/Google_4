# CLAUDE.md

Guidance for working in this repository.

## Project overview

Google_4 is a small static project containing **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs entirely in the browser as a single HTML5 canvas page.

Files:

- `index.html` — the whole game: markup, CSS (inline `<style>`), and JavaScript (inline `<script>`, wrapped in one IIFE).
- `README.md` — minimal placeholder; no setup instructions.

There is no build step, no package manager, no bundler, no test suite, and no external dependencies. Do not add any of these unless the user asks.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests or linters configured. Verify changes by loading the page and playing through the affected behaviour. For visual or layout changes, check both desktop and a phone-sized viewport, since the game supports touch controls.
- Keep the game working as a single self-contained file unless the user explicitly asks for a restructure.

## Code layout inside `index.html`

The script is a single `(function () { ... })()` block. Roughly in order:

1. **DOM references** — `document.getElementById(...)` lookups for HUD, overlay, touch controls, and buttons.
2. **Storage keys** — `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED` (all prefixed `skyfighter.`). Persisted via `localStorage`.
3. **Adaptive performance** — `trackPerf(dt)` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low).
4. **Tuning tables** — `DIFFICULTIES` (spawn rates, enemy speed, shot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky/cloud/sun palettes), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six bosses with HP multipliers and colours).
5. **Audio** — a lazily created `AudioContext` (`ensureAudio`), with `beep` and `noiseBurst` helpers and named `sfx` entries.
6. **HUD helpers** — `renderHearts`, `renderBombs`, `flashHit`, `flashBomb`, `showComboPop`, `showStageBanner`, `screenShake`.
7. **Resize** — `resize()` fits a `BASE_W × BASE_H` (480 × 720) logical canvas into the viewport.
8. **Input** — keyboard state map (`keys`), virtual joystick and buttons for touch, and mouse steering/firing on the canvas.
9. **Game state** — `resetGame()` and top-level mutable state (`score`, `lives`, `running`, `paused`, `gameOver`, and so on).
10. **Drawing** — `drawPlane`, `drawBossShip`, and the other canvas drawing routines.
11. **Entities and mechanics** — `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `spawnExplosion`, `addScore` (with kill-chain multiplier via `breakChain`), `useBomb`, `fireWeapon`, `applyPowerUp`, and `fireRadial`.
12. **Main loop** — `update(dt)` advances the simulation; the render pass runs each frame. `togglePause()` handles pause/resume.

When adding a feature, follow this structure: put new tuning values in the existing constant tables rather than hard-coding them in logic, and add new DOM hooks near the other element lookups.

## Game conventions

- **Logical resolution** is 480 × 720. Game coordinates are in this space; `resize()` handles scaling. Do not hard-code device pixel sizes.
- **Time step** is driven by `dt` from the main loop. Movement and timers should use `dt`, not frame counts.
- **Difficulty** is read from `DIFFICULTIES[difficulty]`. New difficulty-dependent values belong in all three entries.
- **Stages** advance every `KILLS_PER_STAGE` kills. Stage-based content (enemy availability via `minStage`, theme palette, boss selection) keys off the current stage.
- **Persistence** uses `localStorage` only for the four `skyfighter.*` keys. Wrap new reads and writes so the game still works if storage is unavailable (private mode, blocked storage).
- **Accessibility**: respect `reducedMotion` (screen shake, flashes, pulses) and keep the `srLive` live region updated for important state changes via `announce(text)`.
- **Touch**: controls are shown only on touch-capable devices (`isTouchDevice`). Keep `touch-action: none` and `user-select: none` on the game surface.
- **Audio** must be started from a user gesture. Call `ensureAudio()` from input handlers, not at load time.

## Style

- Plain ES2015+ JavaScript, no transpilation, no modules.
- Match the existing style: two-space indentation, single quotes in JS, `const` by default, `let` for mutable state, arrow functions for callbacks.
- Keep the CSS in the existing `<style>` block and reuse the existing colour values and visual patterns (pill-style HUD stats, glassmorphic overlay card).
- Avoid new global variables; everything lives inside the IIFE.

## Git workflow

- Develop on the branch assigned for this session. Do not push to other branches without explicit permission.
- Make focused commits with descriptive messages that explain the gameplay or UI change.
- Do not open a pull request unless the user asks for one.
