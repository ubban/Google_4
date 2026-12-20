# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single HTML5 canvas page.

Files:

- `index.html` — the entire game: markup, inline CSS (`<style>`), and inline JavaScript (`<script>`, wrapped in one IIFE with `'use strict'`).
- `README.md` — placeholder; currently just the repo name.

There is no build step, package manager, test suite, or linter configured. Do not add one unless asked.

## Running and testing

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`) and browse to it.
- There are no automated tests. Verify changes by playing the game in a browser: start a run, check weapons, bombs, bosses, pause/resume, mute, reduced-motion, and difficulty switching.
- For a quick syntax check of the inline script, extract it and run `node --check` on the extracted file (keep the extracted file outside the repo).

## Architecture of `index.html`

Everything lives in one file. Keep it that way unless the user asks for a split.

- **Markup/CSS**: HUD (score, best, multiplier, weapon, hearts, bombs, stage banner, combo pop), overlay card (title, stats, difficulty buttons, start button), touch controls (joystick zone, FIRE, BOMB), boss health bar, and a vignette/flash for low-health and hit feedback. Colors and layout are inline; keep the existing dark, glassmorphic style.
- **Canvas**: a fixed logical size of `BASE_W = 480` × `BASE_H = 720`, scaled by `resize()` to fit the viewport. Game coordinates should stay in these base units.
- **Config constants** (near the top of the script):
  - `DIFFICULTIES` — `easy` / `normal` / `hard`, controlling spawn timing, enemy speed, enemy fire chance, starting lives, starting bombs, and boss HP multiplier.
  - `KILLS_PER_STAGE` — kills needed before a boss wave.
  - `THEMES`, `ENEMY_TYPES`, `BOSSES` — stage visuals, enemy stats, and boss definitions. `BOSS_PATTERNS` holds the boss bullet-pattern functions (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`).
- **Persistence**: `localStorage` keys are prefixed `skyfighter.`:
  - `skyfighter.bestScore`
  - `skyfighter.muted`
  - `skyfighter.difficulty`
  - `skyfighter.reducedMotion`

  Every access to `localStorage` must stay wrapped so the game still works when storage is unavailable (private mode, blocked site data). Do not add new keys without a clear reason.
- **Audio**: synthesized with the Web Audio API (`beep`, `noiseBurst`, panned by `panFor`). Audio starts only after a user gesture via `ensureAudio()`. Respect the mute setting.
- **Game loop**: `loop(now)` → `update(dt)` → `draw()`. `update` handles input, spawning, collisions (`rectsOverlap`), power-ups, bombs, and boss logic. `draw` renders planes (`drawPlane`, `drawBossShip`), clouds, and effects. Keep logic in `update` and rendering in `draw`.
- **Input**: keyboard (arrows/WASD move, Space fire, X or Shift bomb, P or Esc pause), mouse (steer and click to fire), and touch (left-side joystick drag, FIRE and BOMB buttons). `touchControls` are shown only on touch devices.
- **Accessibility**: `announce()` writes to the `srLive` live region; `reducedMotion` disables screen shake and similar effects. Preserve both when adding new feedback.

## Conventions

- Keep the single-file, no-dependency design. Do not introduce frameworks, bundlers, CDNs, or npm packages without asking.
- Match the existing style: 2-space indentation, `const`/`let`, arrow functions for callbacks, and short helper functions with descriptive names.
- Use the section comments already in the script (e.g. `// ---------- Input ----------`) to group new code.
- Keep new visuals consistent with the existing palette (sky blues, `#0b1d3a` / `#05122b` backgrounds, `#1976d2` accent).
- Keep the page usable at phone width and avoid horizontal scroll; the page is fixed to the viewport.
- Don't add comments that narrate the change. Comment only non-obvious logic.

## Git workflow

- Develop on the branch the session names (currently `claude/gifted-tesla-prehi3`). Do not push to `main` without explicit permission.
- Commit only when asked. Do not create pull requests unless explicitly requested.
- Commit messages should be short and imperative, with a body when the change needs explaining.

## Things to avoid

- Don't rewrite `index.html` wholesale; make targeted edits so the diff stays reviewable.
- Don't remove the `'use strict'` IIFE wrapper or leak new globals.
- Don't change the `localStorage` key names; existing players' saved best scores and settings depend on them.
- Don't commit secrets or local settings files.
