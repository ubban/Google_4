# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up rendered on an HTML5 `<canvas>`.

## Repository layout

| Path        | Purpose                                                                 |
|-------------|-------------------------------------------------------------------------|
| `index.html`| The entire game: inline CSS (~lines 10–362), markup, and one inline `<script>` (~line 422 onward). |
| `README.md` | Minimal placeholder.                                                    |
| `CLAUDE.md` | This file.                                                              |

There is no build step, package manager, test suite, or linter configured. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, e.g. `python3 -m http.server` and visit `http://localhost:8000`.

## Architecture of `index.html`

- **Single file, single page.** Keep CSS, markup, and JS in `index.html` unless the user asks for a split.
- **Fixed logical resolution:** `BASE_W = 480`, `BASE_H = 720`; `resize()` scales the canvas to the viewport.
- **Game loop:** `loop(now)` → `update(dt)` → `draw()`. Pause is handled by `togglePause()`.
- **Tunables live in constants near the top of the script:**
  - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rate, enemy speed, enemy fire chance, starting lives and bombs, boss HP multiplier.
  - `KILLS_PER_STAGE` (18): kills needed before a stage boss.
  - `THEMES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`: visual themes, enemy and boss definitions, and boss attack patterns (radial, aimed spread, columns, spiral, cross, homing, double ring).
- **Persistence** uses `localStorage` with the `skyfighter.*` prefix: `bestScore`, `muted`, `difficulty`, `reducedMotion`. Wrap any new storage access in try/catch, since storage can be blocked (private windows, strict settings).
- **Audio** is synthesized with the Web Audio API (`beep`, `noiseBurst`). Audio is created lazily in `ensureAudio()` after the first user gesture.
- **Accessibility:** `announce()` writes to a live region; respect the `reducedMotion` flag for screen-shake and similar effects.

## Controls (for reference when testing)

- Move: arrow keys or `WASD`; mouse moves the ship toward the cursor; on touch devices, drag on the left side to fly.
- Fire: `Space`, holding the mouse button or canvas press, or holding the on-screen FIRE button (touch).
- Smart bomb: `X` or either `Shift`.
- Pause: `P` or `Esc`.
- Weapons toggle between Vulcan and Laser through power-ups (`applyPowerUp`).

## Conventions

- Plain ES2015+ JavaScript, no frameworks, no transpilation. Match the existing style (2-space indent, `const`/`let`, single quotes in JS).
- Prefer small, targeted edits over restructuring the file.
- Keep the game playable on mobile: preserve the viewport meta, `touch-action: none`, and the touch controls.
- Do not introduce external CDN dependencies or network calls without asking.
- Never commit secrets or personal data.

## Verification

Since there are no automated tests, verify gameplay changes by loading `index.html` in a browser and exercising the affected path: starting a run, each difficulty, stage transitions and bosses, bomb use, pause, and game over. For visual or layout changes, check both desktop and a phone-sized viewport.

## Git workflow

- Development branch: `claude/gifted-tesla-knrc7j`. Push there; do not push to `main` without explicit permission.
- Do not create pull requests unless the user asks for one.
- Keep commits focused, with imperative, descriptive subject lines.
