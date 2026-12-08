# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single self-contained HTML5 canvas page.

- `index.html` — the entire game: markup, CSS, and one inline `<script>` (an IIFE). There is no build step, no bundler, and no external dependencies.
- `README.md` — minimal; currently only a title line.

Nothing else lives in the repo. Do not add a package manager, build tooling, or external CDN dependencies unless the user asks for them.

## Running and verifying

- Open `index.html` directly in a browser, or serve the folder with any static server (for example `python3 -m http.server`).
- There is no test suite, linter, or build command configured.
- A quick syntax check of the inline script is possible with Node:
  ```bash
  node -e "const s=require('fs').readFileSync('index.html','utf8');const m=s.match(/<script>([\s\S]*?)<\/script>/);new Function(m[1]);console.log('inline script parses OK')"
  ```
- For behavior changes, verify in a real browser (gameplay, HUD, touch controls, pause, and game-over flow), not just by reading the code.

## Code structure (inside `index.html`)

The script is organized by section comments (`// ---------- ... ----------`). Key areas:

- **Config constants** — `DIFFICULTIES` (spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), stage palettes (`sky`, `cloud`, `sun`, `name`), and boss designs (`name`, colors, `hpMul`).
- **Persistence** — `localStorage` keys, all prefixed `skyfighter.`: `bestScore`, `muted`, `difficulty`, `reducedMotion`. Reads and writes are direct; keep them consistent with these keys.
- **Audio** — a WebAudio `sfx` helper (`beep`, `noiseBurst`, panning). Audio starts only after a user gesture via `ensureAudio()`.
- **Input** — keyboard (`keys[e.code]`), touch joystick and buttons, and mouse. Mouse and touch are wired separately; keep both working when changing controls.
- **Game state** — `resetGame()`, `update(dt)`, and `draw()`, driven by `requestAnimationFrame` through `loop(now)`. Gameplay logic lives in `update`; rendering lives in `draw` and its helpers (`drawPlane`, `drawBossShip`, `drawClouds`).
- **Weapons and bosses** — `fireWeapon()` (Vulcan/Laser, 3 levels each), `applyPowerUp()`, boss attack patterns (`fireRadial`, `fireAimedSpread`, `fireSpiralBurst`, `fireHomingSeeded`, and others), `updateBoss()`, `killBoss()`.
- **Smart bombs and scoring** — `useBomb()`, `addScore()`, and the kill-chain multiplier (`breakChain()`).
- **UI** — HUD elements (score, best, multiplier, weapon, hearts, bombs, boss bar), overlay card, stage banner, combo popups, and screen shake. A `#srLive` region carries screen-reader announcements through `announce()`.

## Conventions

- Keep the game as one file unless the user explicitly asks to split it.
- Stay in plain JavaScript and the existing style: `'use strict'` inside the IIFE, `const`/`let`, arrow functions, and 2-space indentation.
- Do not introduce global variables. Everything stays inside the IIFE.
- Use `localStorage` only through the existing `STORAGE_*` constants. The current reads and writes are not wrapped in try/catch; when adding new storage access, wrap it so the game still works if storage is blocked.
- Respect the `reducedMotion` flag (initialized from `prefers-reduced-motion`, toggled by the 🎆/🚫 button, and reflected by the `reduced-motion` body class) when adding screen shake, flashes, or other motion effects.
- Keep the layout working on phones: the canvas scales to fit a fixed `480×720` logical size (`BASE_W` / `BASE_H`), and touch controls must remain usable.
- Keep the screen-reader live region (`#srLive`, `role="status"`) and the `announce()` helper working when adding new status messages. The page has few other ARIA attributes, so add labels for new interactive controls.

## Gameplay tuning

- Tune difficulty in the `DIFFICULTIES` table rather than scattering magic numbers through the update logic.
- Stage progression advances after `KILLS_PER_STAGE` kills and ends in a boss fight. Stage palettes and boss designs cycle by stage index.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-5cvwnb`). Do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
- Commit messages should be short and imperative. Describe the gameplay or UI change, not the file edit.
