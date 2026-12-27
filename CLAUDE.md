# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a single-page browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up. The entire game lives in one file, `index.html` (~1,670 lines), with inline `<style>` and `<script>` blocks. There is no build step, no package manager, no bundler, and no test suite.

- `index.html` — the whole game (markup, CSS, and JavaScript).
- `README.md` — minimal project readme.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server (for example `python3 -m http.server`).
- There are no automated tests or lint tasks. Verify changes by playing the game in a browser, ideally on both desktop (keyboard) and a touch-sized viewport (on-screen joystick and fire button).

## Code layout (inside `index.html`)

The `<script>` block is organized roughly as follows:

- **Config tables** — `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`. Balance changes usually belong here.
- **Persistence** — `localStorage` keys prefixed `skyfighter.` (best score, mute, difficulty, reduced motion). Renaming a key resets players' saved settings, so do so deliberately.
- **Audio** — Web Audio helpers (`ensureAudio`, `beep`, `noiseBurst`). Audio is created lazily on the first user gesture.
- **HUD and feedback** — hearts, bombs, stage banner, combo pop, screen shake, hit and bomb flashes.
- **Input** — keyboard (`keys` map and `keydown`/`keyup`), a touch joystick (`joystickStart`/`joystickMove`/`joystickEnd`), a fire button, and mouse/canvas pointer handling.
- **Game state and loop** — `resetGame()`, `update(dt)`, and the draw functions (`drawPlane`, `drawBossShip`). State lives in top-level `let` variables (score, lives, stage, kills, chain/multiplier, and so on).
- **Spawning and combat** — `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `fireWeapon`, `useBomb`, `applyPowerUp`, and the boss attack patterns (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`).
- **Performance** — `trackPerf` adjusts a `quality` level (full, medium, low) at runtime.

## Gameplay facts to keep in sync

- **Controls:** hold Space to fire. Shift (either side) or X uses a smart bomb. P or Escape toggles pause. Arrow keys or WASD move the ship. On touch, the on-screen joystick moves the ship and the fire button fires.
- **Difficulties:** `easy`, `normal` (default), and `hard`. Each sets spawn rate, enemy speed, enemy shot chance, starting lives, starting bombs, and boss HP multiplier.
- **Stages:** each stage requires `KILLS_PER_STAGE` (18) kills before its boss appears.
- **Lives and bombs:** the starting count depends on difficulty; see `DIFFICULTIES`.

If you change any of these values, update this section and the on-screen overlay copy (`#overlaySub` and the help text) together.

## Conventions

- Keep the game self-contained in `index.html`. Do not add external dependencies, CDN scripts, or a build step unless the user asks for one.
- Preserve the `prefers-reduced-motion` and `reduced-motion` handling when adding visual effects; effects that shake or flash should respect the reduced-motion setting.
- Keep touch and keyboard controls working together. Any new action needs both a keyboard binding and a touch affordance.
- Use `const`/`let` and the existing helper naming style. Keep magic balance numbers in the config tables rather than inline.
- Don't use `localStorage` keys outside the `skyfighter.` prefix.

## Git

- Development branch: `claude/gifted-tesla-ltplt6`. Push there; do not push to other branches without explicit permission.
- Write clear, imperative commit messages that describe the gameplay or code change.
- Don't open pull requests unless the user asks.
