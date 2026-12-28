# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A small, dependency-free static web project. The only real deliverable is **Sky Fighter**, a Raiden-style vertical shoot-em-up rendered on a single HTML5 `<canvas>`.

## Files

| Path | Purpose |
|------|---------|
| `index.html` | The entire game: markup (~line 1–421), CSS (`<style>`, ~line 10–361), and one inline `<script>` IIFE (~line 422 onward). |
| `README.md` | Placeholder title only. |

There is no build step, no package manager, no test suite, and no bundler. Open `index.html` in a browser (or serve the directory with any static server) to run it.

## Working conventions

- Keep the game a **single self-contained file** unless the user asks to split it. Do not add npm dependencies or a build pipeline without being asked.
- All game code lives inside one IIFE in the inline `<script>`. Helper functions and constants are declared inside it; do not leak globals.
- Verify changes by loading `index.html` in a browser (a headless Chromium/Playwright run works) rather than by reading alone, especially for input, audio, and rendering changes.
- Keep the existing code style: 2-space indent, `const`/`let`, single quotes in JS, and section comments like `// ---------- Input ----------`.

## Architecture of the game script

Sections appear in this order inside the IIFE:

1. **DOM refs** – `getElementById` lookups for HUD, overlay, touch controls, and buttons.
2. **Storage keys** – `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion` (all `localStorage`).
3. **Adaptive performance** – `trackPerf` samples frame time and steps a `quality` level (0 full, 1 medium, 2 low).
4. **Tuning tables**
   - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn rate, enemy speed, shoot chance, lives, bombs, boss HP multiplier.
   - `KILLS_PER_STAGE` = 18 (stage advances after this many kills).
   - `THEMES` – six background palettes cycled by stage.
   - `ENEMY_TYPES` – `grunt`, `interceptor` (weaving), `tank` (4 HP, unlocks at stage 2).
   - `BOSSES` – six boss designs (VANGUARD → TITAN), each with a colour set and `hpMul`.
5. **Audio** – `ensureAudio`, `beep`, `noiseBurst`, and an `sfx` object. Audio is created lazily on first user gesture.
6. **UI helpers** – hearts/bombs rendering, flashes, combo pop, stage banner, screen shake, mute and motion toggles, difficulty buttons.
7. **Input** – keyboard (`keys[e.code]`), touch joystick + fire/bomb buttons, and mouse on the canvas.
8. **Game state and entities** – `resetGame`, `spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`, `spawnExplosion`, scoring with a kill-chain multiplier (`addScore`, `breakChain`).
9. **Weapons and bombs** – `fireWeapon` (vulcan / laser, 3 levels each), `useBomb` (clears the screen, damages bosses), `applyPowerUp`.
10. **Boss patterns** – `BOSS_PATTERNS` built from `fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`; driven by `updateBoss` and finished by `killBoss`.
11. **Lifecycle** – `loseLife`, `endGame`, `togglePause`.
12. **Rendering** – `drawPlane`, `drawBossShip`, `drawClouds`, and `draw()`.
13. **Main loop** – `update(dt)` then `draw()` in `loop(now)`, started from the start button.

## Gameplay facts worth preserving

- **Controls:** Arrow keys or `A`/`D`/`W`/`S` to move; `Space` to fire (`preventDefault` is applied to Space); `X`, `Shift` to bomb; `P` or `Esc` to pause. Touch uses a left joystick zone and right-side fire/bomb buttons. Mouse moves and fires on the canvas.
- **Power-ups:** `life` (+1 life, capped at `maxLives`), `bomb` (+1 bomb, capped at `maxBombs`), `weapon` (raises weapon level 1→3, then toggles vulcan ↔ laser and resets to level 1).
- **Bombs and lives** start at the difficulty's values; the HUD shows hearts and bomb pips.
- **Persistence:** only best score, mute, difficulty, and reduced-motion are saved. Nothing is sent to a server.
- **Reduced motion** defaults to the OS `prefers-reduced-motion` setting until the user toggles it.

## When editing

- Tuning numbers live in the tables near the top of the script (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`). Prefer changing those over hard-coding new magic numbers in logic.
- Any new `localStorage` key should use the `skyfighter.` prefix and be declared alongside the existing `STORAGE_*` constants.
- Any new HUD element needs its DOM ref in the "DOM refs" block and, if it is updated during play, a render helper in the UI helpers section.
- Keep the touch and keyboard paths in step: a new action should be reachable from both.
- Respect reduced-motion: the toggle sets a `reduced-motion` class on `<body>`, which the CSS uses to tone down effects. Mirror that in any new shake or flash effect rather than adding a separate switch.

## Git

- Development branch for this work: `claude/gifted-tesla-n4xkxc`.
- Commit messages: imperative, descriptive subject; body explains the why when it is not obvious.
