# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` holds a single browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up.

- `index.html` is the entire game: markup, CSS (`<style>`, ~lines 10–362), canvas element, and one IIFE `<script>` (~line 422 onward). There is no build step, bundler, package manager, or test suite.
- `README.md` is a placeholder and carries no project documentation.
- Git: default working branch for this session is `claude/gifted-tesla-ohn0d2`.

## Running and checking changes

- Open `index.html` directly in a browser, or serve the folder with any static server (for example `python3 -m http.server`).
- There are no automated tests or linters. Verify changes by playing the game in a browser, including the mobile/touch path when touching input code. A headless Playwright check is fine for smoke-testing (start the page, confirm no console errors, confirm the canvas renders).
- Keep it dependency-free: no new libraries, CDNs, or build tooling unless the user asks.

## Code layout inside `index.html`

The script is one IIFE. Key sections, in source order:

1. **Storage keys** (`STORAGE_*`): `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`. Persisted via `localStorage`.
2. **Config tables**: `DIFFICULTIES` (easy / normal / hard: spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six stage palettes), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled by stage).
3. **Audio**: lazily created `AudioContext` (`ensureAudio`), `beep` and `noiseBurst` helpers, and a named `sfx` set. Audio is muted by a stored flag.
4. **HUD and feedback**: hearts/bombs rendering, hit and bomb flashes, combo popups, stage banner, screen shake, and an `announce` live region for screen readers.
5. **Canvas and input**: fixed logical size `BASE_W × BASE_H` = 480 × 720, scaled to fit by `resize()`. Keyboard (arrows/WASD, Space to fire, X/Shift for bomb, P/Escape to pause), touch joystick plus fire/bomb buttons, and mouse steering on the canvas.
6. **Game state and logic**: `resetGame`, `update(dt)` (player, enemies, bullets, collisions, power-ups, stage progression), `applyPowerUp`, `useBomb`, `fireWeapon`.
7. **Bosses**: `BOSS_PATTERNS` (attack scripts per boss), `updateBoss`, `killBoss`, and helpers such as `fireRadial`, `fireAimedSpread`, `fireCross`, `fireHomingSeeded`.
8. **Rendering**: `drawPlane`, `drawBossShip`, and related draw functions.
9. **Loop**: `loop(now)` at the end, driven by `requestAnimationFrame`, with a delta time clamp. `trackPerf` samples frame timing.

Game-over flow lives in `loseLife` and `endGame`. `endGame` writes the best score back to storage.

## Conventions

- Keep the single-file structure. New code goes in the existing IIFE and follows its style: `const` for config tables, `camelCase` functions, `UPPER_SNAKE` for constants and storage keys.
- Tuning values belong in the config tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`), not scattered as magic numbers.
- Respect the reduced-motion setting (`reducedMotion`) when adding screen shake, flashes, or other motion effects.
- Any new control must work on both keyboard and touch. Keep `touchstart` handlers `{ passive: false }` where they call `preventDefault`.
- Audio must not start before a user gesture; use `ensureAudio()`.
- Keep the mute, difficulty, and reduced-motion toggles working and persisted.

## Git

- Commit only when asked. When committing, use clear messages describing the gameplay or code change.
- Push only to the branch the session specifies.
