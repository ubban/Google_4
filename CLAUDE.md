# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a single-file, Raiden-style vertical shoot-'em-up that runs in the browser. There is no build step, no bundler, no package manager, and no test suite.

Files:

- `index.html` — the entire game: markup, CSS (`<style>`, roughly lines 10–361), and JavaScript (`<script>`, starting around line 422). Everything is inside one IIFE.
- `README.md` — a stub. It contains only a title and a timestamp line.
- `CLAUDE.md` — this file.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`). No install is needed.

## Verifying changes

There are no automated tests or linters configured. To check a change:

1. Load `index.html` in a browser and confirm there are no console errors.
2. Exercise the affected path: start a run, fire, trigger a bomb, reach a boss, pause/resume, game over, and restart.
3. For layout or input changes, check both desktop (keyboard/mouse) and touch controls. Touch controls are shown only when `isTouchDevice` is true (checked around line 779), so test them by emulating a touch device.

Headless Chromium with Playwright is a reasonable way to automate step 1–2 if needed.

## Architecture

### Markup and styling

- `#container` wraps everything. Inside it: `#gameCanvas` (the 2D canvas), `#hud` and `#topBar` (score, best, multiplier, weapon, hearts, bombs), `#bossBarWrap`, `#comboPop`, `#stageBanner`, `#touchControls` (joystick, fire, bomb), and `#overlay` (title, difficulty buttons, stats, start button).
- Styling is plain CSS in the `<style>` block. Reduced motion is applied by the `body.reduced-motion` class.

### Game loop

- A single `requestAnimationFrame` loop (`loop(now)`) computes `dt` (clamped to 0.05 s), calls `trackPerf`, then `update(dt)` and `draw()` while `running && !paused`.
- `trackPerf` adapts a `quality` level (0 full, 1 medium, 2 low) from a rolling average of frame times. Use it to scale effects, not to change gameplay.

### Constants to know

- `BASE_W = 480`, `BASE_H = 720` — logical play field; `resize()` scales the canvas to fit.
- `DIFFICULTIES` — per-difficulty spawn rate, enemy speed, enemy shot chance, starting lives and bombs, and boss HP multiplier. Persisted under `skyfighter.difficulty`.
- `KILLS_PER_STAGE = 18` — kills needed to advance a stage.
- `THEMES` — six sky palettes, selected by `(stage - 1) % THEMES.length`.
- `ENEMY_TYPES` — `grunt`, `interceptor` (weaving), `tank` (4 HP, stage 2+).
- `BOSSES` — six bosses, each with a name, colors and HP multiplier.
- `BOSS_PATTERNS` — bullet-pattern functions (`fireRadial`, `fireAimedSpread`, `fireCross`, `fireHomingSeeded`, etc.) used by `updateBoss`.

### Audio

- Web Audio is created lazily by `ensureAudio()`, which runs on the first user gesture. Do not create an `AudioContext` at load time; browsers will block it.
- Sound effects are synthesized (`beep`, `noiseBurst`). There are no audio asset files.
- Mute is persisted under `skyfighter.muted`.

### Input

- Keyboard: arrows/WASD move, Space fires, X or Shift drops a bomb, P or Esc pauses. Space's default is prevented so the page does not scroll.
- Mouse/pointer: `canvasPointFromEvent` maps pointer position to play-field coordinates to steer; click fires.
- Touch: a left-side joystick (`joystickStart/Move/End`), a fire button, and a bomb button. Touch handlers use `{ passive: false }` where they call `preventDefault`.

### Persistence

`localStorage` keys (all prefixed `skyfighter.`):

| Key | Meaning |
| --- | --- |
| `bestScore` | Highest score |
| `muted` | `'1'` when muted |
| `difficulty` | `easy` / `normal` / `hard` |
| `reducedMotion` | `'1'` / `'0'`; defaults to the OS `prefers-reduced-motion` setting if unset |

Wrap any new storage access in care for private browsing and disabled storage if you extend it.

### Accessibility

- `#srLive` is an `aria-live` region; use `announce(text)` to push status messages to screen readers.
- Respect `reducedMotion` when adding screen shake, flashes, or other motion effects. `screenShake` and `flashHit` are the existing examples.

## Conventions

- Keep the game in the single `index.html` file unless the user asks for a split. Do not introduce a build step or framework without being asked.
- Use `const`/`let`, arrow functions, and the existing naming style (camelCase for functions and variables, SCREAMING_SNAKE_CASE for constants).
- Keep the code inside the IIFE; do not add new globals.
- Match the existing indentation (2 spaces) and the section comments (`// ---------- Name ----------`).
- Add a new difficulty, enemy, boss, or theme by extending the existing table, not by copying logic.
- Gameplay numbers (speeds, spawn rates, HP, scores) are tuned by feel; change them deliberately and mention the change in the commit message.

## Git

- Development branch for this work: `claude/gifted-tesla-8i2fad`.
- Commit messages should be short and imperative, describing the player-visible or code-level change.
- Do not commit local-only files such as `.claude/settings.local.json`.
