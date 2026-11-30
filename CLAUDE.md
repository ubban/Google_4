# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

Sky Fighter, a Raiden-style vertical shoot-'em-up that runs in the browser. The whole game is a single self-contained file, `index.html` (inline CSS, inline JavaScript, drawn on a `<canvas>`). There is no build step, no bundler, no dependencies, and no external network calls. `README.md` is a placeholder.

## Repository layout

- `index.html` — the entire game (~1,670 lines):
  - `<head>`: meta tags, favicon as an inline SVG data URI, and a `<style>` block (lines ~10–360) for the HUD, overlays, touch controls, and themes.
  - `<body>` (line ~361): the `#gameCanvas` canvas plus HUD and overlay elements.
  - `<script>` (line ~422 onward): all game logic, in one IIFE-style block.
- `README.md` — project title only.
- `CLAUDE.md` — this file.

## Architecture of the game script

Within the `<script>` block, the code is organized roughly as:

1. **DOM references and constants** — cached element lookups, `STORAGE_*` keys, `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six boss designs, cycled by stage).
2. **Persistence and settings** — best score, mute, difficulty, and reduced-motion preference via `localStorage`, wrapped in the `STORAGE_*` keys.
3. **Audio** — a lazily created `AudioContext` (`ensureAudio`) with synthesized `beep()`/`noiseBurst()` sound effects and a `sfx` table. Audio starts only after a user gesture.
4. **HUD and feedback** — hearts/bombs rendering, combo pop, stage banner, screen shake, hit/bomb flashes, and an `announce()` helper that writes to the screen-reader live region.
5. **Responsive scaling** — the logical play field is `BASE_W` × `BASE_H` (480×720); `resize()` scales it to the window (capped at 1.6×).
6. **Input** — keyboard (`keys` map keyed by `e.code`), mouse/pointer targeting, and a touch joystick plus fire/bomb buttons.
7. **Gameplay** — `resetGame`, `spawnEnemy`, `spawnBoss`, `update(dt)`, `fireWeapon`, `useBomb`, `applyPowerUp`, `BOSS_PATTERNS` (bullet patterns per boss), `updateBoss`, `loseLife`, `endGame`, `togglePause`.
8. **Rendering** — `draw()` and helpers (`drawPlane`, `drawBossShip`, `drawClouds`). Uses a `quality` level (0 full, 1 medium, 2 low) that is adjusted at runtime from measured frame times (`trackPerf`) and reduces particle counts and glow.
9. **Main loop** — `loop(now)` calls `update` and `draw` each frame using a delta-time value.

## Controls (for reference when testing)

- Move: arrow keys or WASD; touch joystick on mobile; mouse/pointer also steers.
- Fire: Space (or hold fire button on touch).
- Bomb: X or Shift (or the bomb button).
- Pause: P or Escape.
- Settings persisted in `localStorage`: best score, difficulty (easy/normal/hard), mute, reduced motion.

## Conventions

- Keep the game in one file unless the user asks for a split. Do not introduce a build step, package manager, or framework without an explicit request.
- Match the existing style: 2-space indentation, single quotes in JS, `const`/`let`, plain ES2015+ features, no transpilation.
- Keep game tuning values in the existing constant tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`, `BOSS_PATTERNS`) rather than hard-coding them in logic.
- Any new per-frame allocation or drawing should respect the `quality` setting and the `reducedMotion` flag.
- Use `localStorage` only inside guarded code paths; the game should still run if storage is unavailable or throws.
- Preserve accessibility hooks: the `srLive` live region (`role="status"`, written via `announce`) and the `prefers-reduced-motion` handling. Add ARIA labels to new controls.
- Preserve mobile behavior: `viewport-fit=cover`, touch controls, and the `touch-action`/passive-listener choices already in place.

## Testing and verification

- There is no test suite, linter, or build configured. Verify changes by opening `index.html` in a browser (for example with `python3 -m http.server` from the repo root, then visiting the page), or with a headless browser if available.
- For gameplay or rendering changes, play through at least one stage transition and a boss fight, and check the HUD, pause/resume, game over, and best-score persistence.
- Test on a narrow (phone-sized) viewport as well as desktop, and confirm the touch controls still respond.
- Check the browser console for errors after changes; the game should run with no uncaught exceptions.

## Git workflow

- Develop on the branch assigned to the session (currently `claude/gifted-tesla-ynu3x8`). Do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
- Commit messages should be short and imperative, describing the gameplay or repo change.

## Things to avoid

- Do not add external CDN scripts, fonts, or analytics to `index.html` without an explicit request.
- Do not commit generated or downloaded assets without asking.
- Do not rename the `STORAGE_*` keys; doing so would silently reset players' saved best score and settings.
