# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

A small, dependency-free front-end project. The only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs as a single self-contained HTML5 canvas page.

Files:

- `index.html` — the entire game: inline `<style>`, the markup for the HUD/overlays/touch controls, and one inline `<script>` IIFE containing all game logic.
- `README.md` — a stub. Currently just a title line plus a stray timestamp; it is not documentation.
- `.git/` — the repo. Work lives on the `claude/gifted-tesla-lcrccb` branch.

There is no `package.json`, no build step, no bundler, no test suite, and no linter configuration. Do not introduce one unless asked.

## Running it

Open `index.html` directly in a browser, or serve the directory with any static server. Nothing needs to be installed.

## Architecture of `index.html`

Everything runs inside one `(function () { 'use strict'; ... })()` block in the inline script. Sections, in file order:

1. **DOM lookups** — every element is fetched once by id at the top (`canvas`, `overlay`, `startBtn`, HUD elements such as `scoreEl`, `heartsEl`, `bombsEl`, touch controls, `bossBarFill`, etc.). If you add a UI element, add its lookup here.
2. **Storage keys** — `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, `skyfighter.reducedMotion`, all in `localStorage`. Changing a key orphans existing player data.
3. **Adaptive performance** — `trackPerf` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low) to keep the frame rate up.
4. **Tuning tables** — the main place to balance the game:
   - `DIFFICULTIES` — `easy` / `normal` / `hard`: spawn rates, enemy speed, enemy shoot chance, starting lives and bombs, boss HP multiplier.
   - `KILLS_PER_STAGE` — kills needed to advance a stage.
   - `THEMES` — background palettes, cycled per stage.
   - `ENEMY_TYPES` — `grunt`, `interceptor` (weaves), `tank` (4 HP). Each has `minStage`, which gates when it can spawn.
   - `BOSSES` — boss names, colours, and `hpMul`.
   - `BOSS_PATTERNS` — bullet patterns (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`).
5. **Audio** — a lazily created `AudioContext` (`ensureAudio`), with `beep` and `noiseBurst` primitives and an `sfx` object built from them. Audio starts only after a user gesture; `ensureAudio()` is called from the start, fire, and bomb handlers.
6. **Input** — keyboard (`keys` map keyed by `KeyboardEvent.code`), a virtual joystick and fire/bomb buttons for touch, and mouse move/down on the canvas.
7. **Game state and lifecycle** — `resetGame`, `update(dt)`, `loseLife`, `endGame`, `togglePause`, `killBoss`. `update` is the simulation step; `draw` is rendering only.
8. **Weapons and power-ups** — `fireWeapon` (Vulcan/Laser, 3 levels), `useBomb` (limited, clears the screen and damages bosses), `applyPowerUp`, `maybeSpawnPowerUp`.
9. **Rendering** — `drawPlane`, `drawBossShip`, `drawClouds`, `draw`. Visual effects (screen shake, hit flash, combo pop, vignette) are gated by `reducedMotion`.
10. **Loop** — `loop(now)` calls `update` and `draw` on `requestAnimationFrame`. Start is wired last, at `startBtn`.

Controls: arrows / WASD to move, Space or the FIRE button to shoot, X / Shift / BOMB to bomb, P / Esc to pause. Mute and reduced-motion toggles live in the top-right icon buttons.

## Conventions

- Keep everything in `index.html` unless the user asks for a split. The single-file layout is intentional.
- Keep the code style already in the file: `const` by default, 2-space indent, short section comments with `// ---------- Name ----------`.
- Put balance numbers in the tuning tables above rather than burying them in logic.
- Anything that touches player-visible motion must respect `reducedMotion`.
- Use `Escape` and `KeyP` for pause; do not rebind them without updating the on-screen hints.
- Preserve the `prefers-reduced-motion` default and the `localStorage` keys so saved scores survive.

## Verifying changes

There are no automated tests. For changes to gameplay or rendering:

1. Open `index.html` in a browser (or use the `run` skill / Playwright for a headless check).
2. Play through at least one full stage and one boss fight on the affected difficulty.
3. Check the touch layout if the change touches HUD or controls, since the controls are positioned for small screens.
4. Check the browser console for errors.

Report what was and was not checked.

## Git

- Develop on `claude/gifted-tesla-lcrccb`. Do not push to other branches without explicit permission.
- Do not open a pull request unless the user asks for one.
- Commit messages should describe the gameplay or code change in the imperative mood, matching the existing history (for example, "Add Sky Fighter: Raiden-style vertical shoot-em-up game").
