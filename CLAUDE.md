# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a single-page browser game called **Sky Fighter**, a Raiden-style vertical shoot-em-up. The whole game lives in one file:

- `index.html` (~1,670 lines): inline `<style>`, the HTML markup, and one inline `<script>` IIFE that holds all game logic and rendering on a `<canvas id="gameCanvas">`.
- `README.md`: a one-line placeholder. It has no setup or usage instructions.

There is no `package.json`, no bundler, no framework, no test suite, and no linter configuration. Opening `index.html` in a browser is the whole run/build process.

## Working in this repo

- **Run it:** open `index.html` directly in a browser, or serve the folder with any static server.
- **Test it:** there are no automated tests. Verify changes by playing the game in a browser. Check the start overlay, each difficulty, pause/resume, bomb, power-ups, boss fights, game over, and the best-score persistence.
- **Keep it a single file** unless the user asks for a restructure. New code belongs in the existing inline `<script>` and `<style>` blocks.
- **Keep changes small and local.** The script is one closure. Most state is `let` variables at the top of the IIFE, so prefer editing the relevant function rather than rewriting the loop.

## Code map (`index.html`)

| Area | Where to look | Notes |
| --- | --- | --- |
| DOM handles | top of `<script>` | `document.getElementById` lookups for every HUD element and button. |
| Storage keys | `STORAGE_*` constants | `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Renaming these wipes saved player settings. |
| Adaptive quality | `trackPerf`, `quality` | Samples frame time over 45 frames and steps quality 0 (full) to 2 (low). |
| Difficulty | `DIFFICULTIES` | Per-level spawn rate, enemy speed, shoot chance, starting lives and bombs, boss HP multiplier. |
| Stages and themes | `KILLS_PER_STAGE`, `THEMES` | After 18 kills in a stage, the boss warning fires. Themes cycle the sky gradient and cloud colors. |
| Enemies and bosses | `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS` | Grunt, interceptor (weaves), tank (4 HP). Six bosses, each with a bullet pattern. |
| Audio | `ensureAudio`, `beep`, `noiseBurst` | Web Audio synth. No audio files. Respects the mute setting. |
| Input | `keydown`/`keyup` listeners, touch joystick, `fireBtn`, `bombBtn`, mouse on canvas | Keyboard: arrows or WASD to move, Space to fire, X or Shift for bomb, P or Escape to pause. Touch has a joystick and buttons. |
| Game state | `resetGame`, `update`, `endGame`, `togglePause`, `loseLife` | `update(dt)` holds the per-frame simulation. `draw()` does the rendering. |
| Rendering | `drawPlane`, `drawBossShip`, `drawClouds`, `draw` | Pure canvas 2D drawing. |
| Main loop | `loop(now)` | `dt` is capped at 0.05 s. Update and draw run only when `running && !paused`. |
| Accessibility | `announce`, `srLive`, reduced-motion toggle, `screenShake` | Screen-reader announcements go through the `srLive` live region. Reduced motion damps screen shake and turns off hit/bomb flashes. |

## Conventions

- Plain JavaScript (ES2017+ syntax such as arrow functions, `const`/`let`, template literals). No modules, no transpilation.
- Keep the file's existing style: two-space indent, single quotes in JS, short helper functions, comments that label sections with `// ---------- Name ----------`.
- Use the `STORAGE_*` constants for any `localStorage` access. Do not hard-code key strings.
- Any new user-facing state change should be announced through `announce()` so screen readers pick it up.
- Respect the reduced-motion setting for new visual effects. Anything that shakes or flashes should check `reducedMotion` (see `screenShake`, `flashHit`, `flashBomb`).
- Do not add external dependencies or CDN links without asking. The game is meant to work offline from one file.

## Git

- Development branch for this work: `claude/gifted-tesla-n15dss`. Commit and push there unless told otherwise.
- Recent history is small (an initial commit plus the Sky Fighter commit), so keep commit messages descriptive and specific to the game change.
- Do not open pull requests unless the user asks for one.
