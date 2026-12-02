# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

This repo contains **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser as a single HTML5 canvas app.

- `index.html` — the entire game: markup, CSS (inline `<style>`), and JavaScript (one inline `<script>` wrapped in an IIFE). About 1,670 lines.
- `README.md` — minimal project readme.

There is no build step, no package manager, no bundler, and no test suite. Do not add one unless asked.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```
python3 -m http.server 8000
```

Then visit `http://localhost:8000/`.

## Architecture of `index.html`

The script is organized roughly in this order inside the IIFE:

1. **Persistence keys** — `localStorage` keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Reduced motion defaults to the `prefers-reduced-motion` media query until the player toggles it. Every access must be wrapped in try/catch, since storage can be unavailable (private windows, blocked site data).
2. **Tuning tables** — `DIFFICULTIES` (spawn rates, enemy speed, shoot chance, starting lives and bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`, and `BOSS_PATTERNS`. Balance changes usually belong here rather than in the update logic.
3. **Audio** — a lazily created Web Audio context (`ensureAudio`) with `beep` and `noiseBurst` helpers. Audio starts only after a user gesture.
4. **HUD and feedback** — hearts, bombs, combo popups, stage banner, screen shake, hit flash. Screen shake and flashes are reduced when reduced-motion is enabled.
5. **Input** — keyboard, touch joystick (`joystickStart/Move/End`), on-screen fire and bomb buttons, and mouse/pointer aiming on the canvas.
6. **Game state** — `resetGame()` initializes state; `update(dt)` advances the simulation; `draw()` renders; `loop(now)` drives the `requestAnimationFrame` loop with a delta-time cap.
7. **Weapons, bosses, power-ups** — `fireWeapon`, `applyPowerUp`, the `fire*` pattern helpers, `updateBoss`, `killBoss`, and `useBomb`.
8. **Lifecycle** — `loseLife`, `endGame`, `togglePause`.

Key points when editing:

- Game logic uses delta time (`dt`). Keep new movement and timers frame-rate independent.
- Enemies, bullets, and power-ups are plain objects in arrays that are filtered each frame. Remove objects that leave the play area to avoid leaks.
- Collision uses `rectsOverlap`. Keep hitboxes in the same coordinate space as the logical canvas (`BASE_W` × `BASE_H` = 480 × 720). `resize()` scales the canvas to fit the viewport.
- Keep the file self-contained. Do not introduce external scripts, stylesheets, or fonts without a specific request.

## Controls (for reference when changing input code)

- **Move:** arrow keys / WASD, mouse position over the canvas (steers the ship), or the touch joystick (drag left side on mobile).
- **Fire:** Space (held), on-screen fire button, or mouse button (held).
- **Smart bomb:** `X` or Shift, or the on-screen bomb button.
- **Pause:** `P` or `Escape`.

## Conventions

- Plain ES2015+ JavaScript, no frameworks, no transpilation.
- Keep the 2-space indentation and single-quoted strings used in the existing file.
- Prefer small, local edits to `index.html`. It is a single file by design; do not split it into modules unless asked.
- Touch and small-screen support matters: any new UI must work at phone width and must not cause page scroll (`overflow: hidden` is set on `html, body`).

## Verifying changes

No automated tests exist. To verify a change:

1. Load `index.html` in a browser and start a game on each difficulty you touched.
2. Check keyboard and touch controls, pause/resume, bomb use, and game over → restart.
3. Confirm no console errors appear (open devtools).
4. For visual changes, check both a desktop viewport and a phone-sized viewport.

## Git workflow

- Default working branch for this session: `claude/gifted-tesla-v5k7v7`.
- Commit messages are short imperative summaries; add a body for anything non-trivial.
- Do not create pull requests unless explicitly asked.
