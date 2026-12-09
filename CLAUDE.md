# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single-page HTML5 canvas game.

- `index.html` — the entire game: inline CSS, markup, and one inline `<script>` (an IIFE). No external assets, libraries, or network calls.
- `README.md` — minimal project title.

There is no package manager, build step, bundler, test suite, or linter. Do not add one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser and checking the affected behaviour, including at phone-sized viewports (the layout and touch controls are designed for mobile).
- Syntax-check the inline script after edits if convenient, e.g. extract the `<script>` block and run `node --check` on it.

## Code layout inside `index.html`

The script is organised roughly in this order; search for the function names rather than relying on line numbers, which drift.

1. **Persistence keys** — `STORAGE_*` constants (`skyfighter.bestScore`, `.muted`, `.difficulty`, `.reducedMotion`). Keep these names stable so saved player data survives updates.
2. **Tuning tables** — `DIFFICULTIES` (spawn rates, enemy speed/fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`. Prefer changing balance here over hard-coding numbers in logic.
3. **Audio** — `ensureAudio`, `beep`, `noiseBurst`, and SFX helpers. Audio is created lazily after a user gesture; keep it that way for browser autoplay rules.
4. **Rendering helpers** — `drawPlane`, `drawBossShip`, `drawClouds`, `draw`. Canvas is a fixed `BASE_W × BASE_H` (480 × 720) internal resolution scaled to fit by `resize()`.
5. **Input** — keyboard handlers, a virtual joystick (`joystickStart/Move/End`), and pointer handling (`canvasPointFromEvent`).
6. **Game logic** — `resetGame`, `update(dt)`, spawning, collisions (`rectsOverlap`), scoring/combo (`addScore`, `breakChain`), weapons (`fireWeapon`), bombs (`useBomb`), power-ups (`applyPowerUp`).
7. **Bosses** — `BOSS_PATTERNS` (bullet-pattern functions such as `fireRadial`, `fireCross`, `fireHomingSeeded`) driven by `updateBoss`; `killBoss`.
8. **Game state flow** — `loseLife`, `endGame`, `togglePause`, and the main `loop(now)` driven by `requestAnimationFrame`.

## Controls (for reference when testing)

- Move: Arrow keys or WASD. Fire: Space, or hold the on-screen fire button.
- Bomb: X or Shift. Pause: P or Escape.
- Mobile: virtual joystick and touch fire.

## Conventions

- **Single file.** Keep the game self-contained in `index.html`. Do not split out modules, add a build step, or pull in CDN dependencies without the user's explicit request.
- **Match existing style.** Two-space indentation, `const`/`let`, plain ES2015+ JavaScript, and the existing naming (`UPPER_CASE` for constant tables, `camelCase` for functions).
- **Time-based updates.** Game logic takes a `dt` argument; keep movement and timers frame-rate independent.
- **Respect reduced motion.** The `reducedMotion` setting gates screen shake and similar effects. New motion effects should honour it.
- **Mute and audio.** All sound should go through the existing mute check so the mute toggle keeps working.
- **Keep the HUD and overlays responsive.** Use the existing `clamp()`-based sizing and safe-area insets so the HUD fits narrow screens.
- **Preserve persistence.** Do not rename or remove `STORAGE_*` keys. Wrap new `localStorage` access in the same defensive style used already, since storage can be unavailable (private mode, blocked site data).

## Git workflow

- Develop on the branch specified for the session; do not push to other branches without permission.
- Commit only when asked or when completing a requested change. Keep commits focused and describe gameplay-visible changes in the message.
- Do not commit secrets or local config files.
- Do not open pull requests unless explicitly requested.

## Keeping this file current

Update this `CLAUDE.md` when the structure, controls, storage keys, or conventions change meaningfully. Keep it short and factual; prefer pointing at function names over line numbers so it stays accurate as the file changes.
