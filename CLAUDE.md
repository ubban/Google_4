# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. The entire game lives in a single self-contained file, `index.html` (inline CSS, inline JavaScript, one `<canvas>`). There is no build step, package manager, test suite, or server requirement.

Files:

- `index.html` — the whole game (≈1,670 lines).
- `README.md` — one-line placeholder.
- `CLAUDE.md` — this file.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`). Nothing needs to be installed.

## Architecture of `index.html`

Everything runs inside one IIFE (`(function () { ... })();`) in the main `<script>` block. Major sections, roughly in file order:

- **Markup and CSS** — overlay screens (title, pause, game over), HUD (score, best, hearts, bombs, stage), touch controls, and styles. A `body.reduced-motion` class disables screen shake and similar effects.
- **Config constants** — `DIFFICULTIES` (easy / normal / hard: spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (six sky palettes cycled per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, each with colors and an HP multiplier), and `BOSS_PATTERNS` (bullet-pattern functions).
- **Persistence** — `localStorage` keys prefixed `skyfighter.`: `bestScore`, `muted`, `difficulty`, `reducedMotion`. Keep the prefix and key names stable; changing them resets players' saved data.
- **Audio** — Web Audio API synthesis only (`beep`, `noiseBurst`, `ensureAudio`). No audio files. Audio is created lazily on first user gesture.
- **Rendering** — `resize()` scales a fixed `BASE_W × BASE_H` (480 × 720) canvas to the viewport. `draw()` renders everything each frame; helpers include `drawPlane`, `drawBossShip`, and `drawClouds`.
- **Input** — keyboard (`keys` map keyed by `KeyboardEvent.code`), touch joystick and fire/bomb buttons, and mouse/pointer via `canvasPointFromEvent`.
- **Game logic** — `resetGame()` initializes state; `update(dt)` advances the simulation (movement, firing, collisions, spawning, power-ups, combo chain); `updateBoss(dt)` drives boss phases; `loseLife()`, `endGame()`, `togglePause()` handle state transitions.
- **Main loop** — `loop(now)` at the bottom computes `dt`, calls `update` and `draw`, and reschedules via `requestAnimationFrame`. `trackPerf(dt)` is a lightweight frame-time monitor.

## Controls (for reference when testing)

- Move: arrow keys or WASD
- Fire: Space (hold), or touch fire button
- Bomb: X or Shift
- Pause: P or Escape
- Mute and difficulty and motion toggles are in the HUD/overlay

## Conventions

- Keep the game as a single file unless the user asks for a restructure. Do not introduce a build tool, bundler, or npm dependencies without explicit approval.
- Stay with vanilla JavaScript and the existing style: `const`/`let`, 2-space indentation, single quotes, section comments like `// ---------- Input ----------`.
- Use `dt`-based movement for anything time-dependent so behaviour holds across frame rates.
- Respect `reducedMotion` for any new screen shake, flashes, or large particle effects.
- Keep touch support working: any new control needs a touch path as well as a keyboard path.
- Preserve the `skyfighter.*` localStorage keys.

## Testing and verification

There is no automated test suite. To verify a change:

1. Open `index.html` in a browser (or use a headless Chromium with Playwright).
2. Play through at least one stage on each difficulty you touched, including a boss fight if boss or bullet logic changed.
3. Check the console for errors, and confirm pause, mute, difficulty, and reduced-motion toggles still work.
4. For layout changes, check both desktop and a narrow/touch viewport.

## Git

- Development branch for this work: `claude/gifted-tesla-uptzwc`.
- Write clear, imperative commit messages describing the gameplay or code change.
- Do not open pull requests unless the user explicitly asks.
