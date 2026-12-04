# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only game is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single self-contained HTML5 canvas page.

- `index.html` — the entire game: markup, CSS (`<style>`, starts near line 10), and JavaScript (`<script>`, starts near line 422). About 1,670 lines.
- `README.md` — placeholder title only.

There is no package manifest, build step, bundler, framework, or test suite. Do not add one unless asked.

## Running the game

- Open `index.html` directly in a browser. No server is required.
- For a quick local server: `python3 -m http.server 8000` from the repo root, then visit `http://localhost:8000`.

## Architecture of `index.html`

- **Single inline script, no modules.** Game state and functions are plain top-level declarations inside the `<script>` block. Keep changes in that style unless a refactor is requested.
- **Rendering:** one `<canvas id="gameCanvas">` drawn with the 2D context. The main loop is `loop(now)` driven by `requestAnimationFrame`; per-frame logic is `update(dt)` and drawing is `draw()`.
- **HUD and overlays** are ordinary DOM elements (score, best, multiplier, hearts, bombs, weapon level, boss bar, stage banner, start/pause/game-over overlay), updated from JS by element ID.
- **Audio** is synthesized with the WebAudio API (`beep`, `noiseBurst`, the `sfx` object). There are no external audio assets, so keep it that way. Audio starts lazily via `ensureAudio()` on user gesture.
- **Adaptive quality:** `trackPerf` watches frame times and steps `quality` between 0 (full), 1 (medium), and 2 (low).
- **Accessibility:** a live region (`srLive`) is used via `announce()`. Honor `prefers-reduced-motion` (the `reducedMotion` flag) for screen shake and similar effects.

### Game data (tunable constants)

- `DIFFICULTIES` — `easy` / `normal` / `hard`: spawn rates, enemy speed and fire chance, starting lives and bombs, boss HP multiplier.
- `KILLS_PER_STAGE` — kills needed to advance a stage (18).
- `THEMES` — six sky palettes, indexed by `(stage - 1) % THEMES.length`.
- `ENEMY_TYPES` — `grunt`, `interceptor`, `tank`, with `minStage` gating when each appears.
- `BOSSES` — six bosses, indexed by `(stage - 1) % BOSSES.length`, with colors and `hpMul`. Attack patterns are the `fire*` functions (radial, aimed spread, columns, spiral, cross, homing, double ring) driven by `updateBoss`.

### Persistence

`localStorage` keys, all prefixed `skyfighter.`:

| Key | Holds |
| --- | --- |
| `skyfighter.bestScore` | Best score |
| `skyfighter.muted` | `'1'` when muted |
| `skyfighter.difficulty` | Selected difficulty |
| `skyfighter.reducedMotion` | Reduced-motion override |

Reads and writes are not wrapped in try/catch today. If you touch them, consider guarding for private-mode or blocked-storage environments.

## Controls

- **Mouse:** move to steer, click to fire.
- **Keyboard:** Arrow keys or WASD to move; Space to fire; X or Shift to drop a smart bomb; P or Escape to pause.
- **Touch:** drag left-side zone (`moveZone`) for the joystick, tap FIRE (`fireBtn`), tap BOMB (`bombBtn`).
- Space's default is prevented so the page does not scroll.

## Conventions

- Keep the game self-contained in `index.html` unless the user asks for a split.
- Do not introduce external CDN scripts or assets without an explicit request. The game currently has none.
- Keep the mobile layout working. The viewport meta disables user scaling and the controls include touch handling.
- Preserve the `skyfighter.*` storage key names so existing players keep their best score and settings.
- Use `const`/`let` and the existing naming style (camelCase functions, UPPER_SNAKE for config tables).

## Verifying changes

No automated tests exist. To check a change:

1. Load `index.html` in a browser and play through at least one stage transition and a boss fight.
2. Check all three difficulties if you changed balance values.
3. Check pause, game-over, and the best-score update.
4. Check touch controls with device emulation if you changed input or layout.
5. Confirm the browser console shows no errors.

## Git

- Development branch for this session: `claude/gifted-tesla-52hfv4`.
- Commit messages use a short imperative summary followed by a body describing the change, matching the existing history.
