# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser.

- `index.html`: the entire game. It contains inline `<style>` and one inline `<script>` (starts around line 422). The game draws on a `<canvas>`, uses a fixed logical size (`BASE_W = 480`, `BASE_H = 720`) that is scaled to fit the viewport, and has touch controls for phones.
- `README.md`: a one-line title. Keep it minimal unless asked to expand it.

There is no build step, no package manager, no test suite, and no linter configured. Do not add one unless the user asks.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- To check a change to the game, load the page in a real browser and play it, rather than relying on reading the code. The Playwright setup in this environment works with `chromium.launch()`.
- After editing, at minimum confirm the page has no JavaScript errors on load (watch the browser console).

## Code layout inside `index.html`

The script is organized by section. Keep new code in the matching section.

- **Constants and storage keys**: `STORAGE_*` keys (`skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`), `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, and `BOSSES`.
- **Audio**: `ensureAudio`, `beep`, `noiseBurst`, and the `sfx` table. Audio is created lazily on the first user gesture; keep it that way, because browsers block audio before a gesture.
- **UI helpers**: HUD rendering (`renderHearts`, `renderBombs`), flashes, banners, and `announce` for screen readers.
- **Input**: `keydown`/`keyup` handlers (keyboard), joystick and fire/bomb buttons (touch), and canvas mouse handlers.
- **Game state and loop**: `resetGame`, `update(dt)`, the spawners (`spawnEnemy`, `spawnBoss`), power-ups, and bomb/weapon logic.
- **Bosses**: `BOSS_PATTERNS` (bullet patterns such as radial, aimed spread, columns, spiral, cross, homing, and double ring), `updateBoss`, and `killBoss`. Bosses cycle through `BOSSES` by stage.

### Controls (keep docs and the overlay text consistent with these)

- Move: arrow keys or WASD, mouse position on the canvas (steer by moving, click to fire), or the drag-left joystick on touch devices.
- Fire: hold Space or the fire button.
- Bomb: `X` or Shift, or the bomb button.
- Pause: `P` or Escape.

## Conventions

- **Single file**: keep the game in `index.html` unless the user asks for a split. Do not introduce a framework, bundler, or external dependency. The page currently loads no external scripts or stylesheets.
- **Keep the frame loop allocation-light**: `update` runs every frame. Avoid creating new objects or closures in hot paths when reusing one is easy.
- **Respect reduced motion and mute**: new visual effects (shake, flashes, pulses) should check the `reducedMotion` setting. New sounds should go through the existing `sfx` / `beep` helpers so the mute setting applies.
- **Persist settings through the existing keys**: use the `STORAGE_*` constants. The current `localStorage` reads at the top of the script are not wrapped in try/catch, so new storage access should be, and existing reads are worth wrapping when touched, so the game still works in private windows or with blocked storage.
- **Mobile first**: the page uses `touch-action: none` and fixed viewport scaling. Test any HUD or control change at phone width, and avoid horizontal scrolling.
- **Keep the existing style**: 2-space indentation, single quotes in JavaScript, and short section comments. Match the surrounding code rather than reformatting unrelated lines.

## Git and workflow

- Develop on the branch assigned for the session. Do not push to other branches without explicit permission.
- Make focused commits with clear messages that describe the gameplay or code change.
- Do not open a pull request unless the user asks for one.
- Do not commit secrets or local settings files.
