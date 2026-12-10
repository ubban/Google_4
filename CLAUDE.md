# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a single-page browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up rendered on an HTML canvas.

- Everything lives in `index.html` (about 1,670 lines): inline `<style>` (lines ~10–359), markup (~361–421), and one inline `<script>` (~422–1667).
- `README.md` is a placeholder with no setup instructions.
- There is no build step, no package manager, no bundler, no framework, no external CDN dependencies, and no test suite or linter configuration.

## Running and verifying

- Run it by opening `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser and exercising the area you changed. Check at least: start, movement, firing, bomb, pause, game over, and the stage/boss flow if you touched combat or progression.
- Test both desktop (keyboard) and touch layouts when you change input or HUD code. Touch controls appear only when `ontouchstart` or `navigator.maxTouchPoints` is present.

## Code layout inside `index.html`

The script is one IIFE-style block with top-level `const`/`let` state. Major sections, in the order they appear:

- **Persistence and settings** (~463–530): `localStorage` keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`.
- **Adaptive quality** (~474–483): `trackPerf` samples frame times and steps `quality` (0 full, 1 medium, 2 low) when frame rate drops or recovers.
- **Tuning tables** (~485–516): `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`.
- **Audio** (~543–680): lazily created `AudioContext` (`ensureAudio`), with `beep` and `noiseBurst` helpers and named SFX.
- **HUD helpers** (~680–750): hearts, bombs, flashes, combo pop, stage banner, screen shake, mute and difficulty setters.
- **Canvas sizing** (~753–780): `BASE_W = 480`, `BASE_H = 720`, scaled in `resize()`.
- **Input** (~764–870): `keys` map on `e.code`, virtual joystick, touch fire button, mouse/pointer handling.
- **Game state and reset** (~865–912): `resetGame()` resets the run-level `let` variables.
- **Rendering** (~913–1020): `drawPlane`, `drawBossShip`, and the rest of the draw code.
- **Spawning and combat** (~1022–1300): `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, `useBomb`, score and chain/multiplier logic.
- **Update loop** (~1148–1302): `update(dt)` handles player movement, collisions, and game flow.
- **Power-ups and boss patterns** (~1304–1420): `applyPowerUp` and the `fire*` bullet-pattern helpers used by bosses.
- **Main loop** (~1640–1667): `requestAnimationFrame(loop)`.

When you add a feature, follow the existing section it belongs to rather than appending new top-level code at the end.

## Controls

- Move: Arrow keys or WASD.
- Fire: Space (hold). Mouse and touch also fire.
- Bomb: X or either Shift key (also the on-screen bomb button).
- Pause: P or Escape.
- Mute, reduced-motion, and difficulty are toggled from on-screen buttons and persisted to `localStorage`.

## Game design constants

- Difficulties (`easy` / `normal` / `hard`) differ in spawn rate, enemy speed, enemy fire chance, starting lives, starting bombs, and boss HP multiplier. Keep these in `DIFFICULTIES`; do not hard-code numbers elsewhere.
- Reaching `KILLS_PER_STAGE` (18) kills in a stage triggers that stage's boss warning and fight. The boss is `BOSSES[(stage - 1) % BOSSES.length]`, so the list of six wraps after six stages. Sky palettes come from `THEMES`.
- Enemy types: `grunt` (stage 1+), `interceptor` (weaving, stage 1+), `tank` (4 HP, stage 2+). Their `minStage` values gate spawning.
- Power-ups: `life`, `bomb`, and `weapon`. Weapon level goes up to 3, then toggles between `vulcan` and `laser`.

Balance changes are gameplay changes. Call them out in your summary and keep them in the tuning tables.

## Conventions

- Plain vanilla JavaScript (ES2015+) and inline CSS. Do not add dependencies, a build step, or external scripts without an explicit request.
- Keep everything in `index.html` unless the user asks you to split it. If you do split it, update this file.
- Match the existing style: 2-space indentation, `const` by default, `let` for mutable state, and the `// ---------- Section ----------` banner comments.
- Preserve accessibility hooks: there is an `srLive` live region used by `announce()`, and `prefers-reduced-motion` is honored. Route new screen-reader announcements through `announce()`.
- Keep the game playable on phone-width screens; the canvas scales through `resize()`.
- Persisted values are read defensively (`Number(...) || 0`, `=== '1'`). Follow that pattern for new keys, and use a `skyfighter.`-prefixed key name.

## Git workflow

- Develop on the branch assigned to the session (currently `claude/gifted-tesla-aac4u8`). Do not push to other branches without explicit permission.
- Commit only when asked, or as part of a task that requires it.
- Do not open pull requests unless the user explicitly asks for one.
