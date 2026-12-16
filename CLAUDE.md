# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. The entire game is one self-contained file:

- `index.html` — markup, inline CSS, and one inline `<script>` (an IIFE with `'use strict'`) containing all game logic, rendering, audio, and input.
- `README.md` — minimal project stub.

There is no build step, package manager, bundler, test suite, linter, or CI configuration. Do not add `package.json`, dependencies, or a framework unless the user asks for one.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser and checking the affected behavior, and check the browser console for errors.
- For headless checks, Playwright with the pre-installed Chromium works; see the environment notes for the browser path.

## Architecture (inside `index.html`)

Read the `<script>` block top to bottom; it is organized by section comments (for example `// ---------- Canvas sizing ----------`).

- **Canvas and scaling:** the logical play field is `BASE_W = 480` by `BASE_H = 720`. `resize()` scales the canvas to fit the viewport, capped at 1.6x. Game coordinates always use the base size, never CSS pixels.
- **Loop:** a single `requestAnimationFrame` loop calls `update(dt)` and then draws. Keep per-frame work cheap; the game spawns many bullets and particles.
- **Difficulty:** the `DIFFICULTIES` table (`easy`, `normal`, `hard`) sets spawn rates, enemy speed, enemy fire chance, starting lives and bombs, and boss HP multiplier. Add new tuning values there rather than hard-coding them.
- **Stages:** `THEMES` holds background palettes and names. `KILLS_PER_STAGE = 18` kills trigger a boss. `BOSSES` holds six boss designs, cycled by `(stage - 1) % BOSSES.length`; `BOSS_PATTERNS` holds each boss's attack pattern, indexed the same way.
- **Weapons and power-ups:** two weapons, `vulcan` and `laser`, each with up to 3 levels. `applyPowerUp` handles `life`, `bomb`, and `weapon` drops. Once the weapon is at level 3, the next weapon pickup switches to the other weapon and resets to level 1.
- **Input:** keyboard (arrows/WASD to move, Space to fire, X or Shift to bomb, P or Escape to pause), mouse (the plane glides toward the pointer over the canvas), and touch (joystick plus fire and bomb buttons). Keyboard handling lives in the `keydown`/`keyup` listeners; `keys` is keyed by `KeyboardEvent.code`.
- **Audio:** Web Audio synthesized in code (`beep`, `noiseBurst`, and the `sfx` object). No audio files. `ensureAudio()` must run from a user gesture because browsers block audio before one.
- **Accessibility:** `announce()` writes to the `srLive` ARIA live region. A reduced-motion setting (initialized from `prefers-reduced-motion`, overridable with the toggle) dampens screen shake; `screenShake()` applies it.
- **Persistence:** `localStorage` keys are `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, and `skyfighter.reducedMotion`. Wrap storage access so the game still works when storage is unavailable (private windows, blocked site data).

## Conventions

- Keep everything in `index.html` unless the user asks for a split. Match the existing style: 2-space indentation, `const`/`let`, arrow functions for callbacks, and section comments.
- Preserve `'use strict'` and the IIFE wrapper. Do not leak globals.
- Keep the `<meta name="viewport">` and `touch-action`/`user-select` rules intact; the game is designed for phones and desktops.
- Prefer small, targeted edits. The file is about 1,700 lines, so read the relevant section before changing it.
- Do not add external script or stylesheet dependencies. The game is fully self-contained and works offline.

## Git workflow

- Develop on the branch assigned for the session. Do not push to other branches without explicit permission.
- Do not create pull requests unless the user asks for one.
