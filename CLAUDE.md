# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a single-page HTML5 canvas game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up with weapons, smart bombs, stages, and bosses.

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (one inline `<script>` IIFE starting around line 422).
- `README.md` — a stub (title only).
- No build step, no package manager, no tests, no external dependencies.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

There is no lint, build, or test command configured. Verify changes by loading the page and playing it (keyboard and, if possible, touch emulation).

## Code layout (inside `index.html`)

The script is organized into sections, roughly in this order:

- **DOM references and constants** — element lookups (`canvas`, `overlay`, HUD elements, touch controls) and `STORAGE_*` localStorage keys (`skyfighter.*`).
- **Adaptive performance** — `quality` (0 full / 1 medium / 2 low) adjusted by `trackPerf` from frame times.
- **Tuning data**
  - `DIFFICULTIES` — `easy` / `normal` / `hard`: spawn rates, enemy speed, enemy fire chance, starting lives and bombs, boss HP multiplier.
  - `KILLS_PER_STAGE` (18) — kills needed to advance a stage.
  - `THEMES` — per-stage sky palettes, cycled by stage.
  - `ENEMY_TYPES` — `grunt`, `interceptor` (weaving), `tank` (4 HP, from stage 2).
  - `BOSSES` — six bosses (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN) with colors and `hpMul`.
  - `BOSS_PATTERNS` — boss attack patterns (around line 1372).
- **Input** — keyboard (`keys` map), mouse (fire button `mousedown`), and on-screen touch controls (joystick, fire, bomb buttons). Pause is `P`/`Esc`; bomb is `X`/`Shift`; fire is `Space`; movement is `WASD` or arrow keys.
- **Audio** — a lazily created `AudioContext` (`ensureAudio`), muted state persisted to localStorage.
- **Simulation** — `update(dt)` (around line 1148) advances the world; `updateBoss(dt)` handles boss logic.
- **Rendering** — `draw()` (around line 1520) with helpers such as `drawPlane`, `drawBossShip`, `drawClouds`.
- **Main loop** — `loop(now)` drives `update` and `draw` via `requestAnimationFrame`.

Persistent state (best score, mute, difficulty, reduced-motion preference) lives in `localStorage` and is read/written with the `skyfighter.*` keys. Keep these key names stable, since changing them resets players' saved data.

## Conventions

- Keep the game as a single self-contained HTML file unless the user asks for a restructure. Do not introduce a build system, bundler, or framework without being asked.
- Keep CSS in the `<style>` block and JS in the existing IIFE. Use `const`/`let` and the existing naming style (camelCase, `STORAGE_*` and `UPPER_CASE` for constants).
- Preserve accessibility hooks: the `srLive` live region (announcements via `announce()`) and `prefers-reduced-motion` handling.
- Preserve mobile behavior: the viewport meta, `touch-action: none`, and the touch control layer. Verify layouts at phone width.
- When changing tuning values, edit the `DIFFICULTIES`, `ENEMY_TYPES`, or `BOSSES` tables rather than hard-coding numbers in the update logic.
- Do not commit changes unless asked. Develop on the designated working branch.

## Git

- Default development branch for this session: `claude/gifted-tesla-dihuz9`.
- Commit messages should be short, imperative, and describe the gameplay or code change.
- Do not create pull requests unless explicitly requested.
