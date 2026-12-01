# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a single self-contained HTML5 canvas page.

| File | Purpose |
| --- | --- |
| `index.html` | The entire game: markup, inline CSS, and one inline `<script>` IIFE (~1,670 lines). |
| `README.md` | Placeholder (just the repo title). |

There is no build step, no package manager, no bundler, and no test suite. Nothing needs to be installed. Open `index.html` in a browser (or serve the directory with any static server) to run the game.

## Running and verifying changes

- **Run:** open `index.html` directly, or `python3 -m http.server` from the repo root and visit `http://localhost:8000`.
- **Verify:** there are no automated tests. For gameplay or visual changes, play the game in a browser and, where possible, check both desktop (keyboard) and touch layouts. Confirm the canvas still resizes correctly (see `resize()`).
- **Syntax check (optional):** the script is a plain inline IIFE with `'use strict'`. To sanity-check syntax, extract the body of the `<script>` block to a temp file outside the repo and run `node --check` on it.

## Architecture of `index.html`

Everything lives in one IIFE. Reading order that matches the file:

1. **Markup and CSS** (top of file, `<style>` block): HUD pills, glassmorphic overlay card, touch controls, boss health bar, vignette/flash overlays. Colors and layout are plain CSS; keep changes local to the relevant selector.
2. **DOM references and constants**: all `getElementById` lookups sit at the top of the script. `STORAGE_*` keys define persistence.
3. **Config tables** (the main tuning surface):
   - `DIFFICULTIES`: spawn rate, enemy speed, enemy fire chance, starting `lives`, starting `bombs`, and `bossHpMul`, per `easy` / `normal` / `hard`.
   - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
   - `THEMES`: six sky palettes that cycle per stage.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaves), and `tank` (multi-hit, unlocks at stage 2). Each has size, HP, speed multiplier, colors, score, and `minStage`.
   - `BOSSES`: four bosses (`VANGUARD`, `BEHEMOTH`, `SPECTER`, `DREADNOUGHT`) with colors and `hpMul`.
   - `BOSS_PATTERNS` (around line 1372): bullet-pattern functions (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`) that bosses cycle through.
4. **Audio**: a Web Audio synth (`ensureAudio`, `beep`, `noiseBurst`, `panFor`). There are no audio files. Sound effects are generated procedurally, and `EXPLODE_SFX` maps enemy types to explosion sounds.
5. **Input** (around lines 769 onward and the touch handlers near 814–840):
   - Keyboard: arrows or `A`/`D`/`W`/`S` to move (arrows/`A` read in `update()`), `Space` to fire, `X` / `Shift` for a smart bomb, `P` / `Esc` to pause.
   - Touch: a virtual joystick in `moveZone`, plus `fireBtn` and `bombBtn`.
   - Pointer input on the canvas is handled via `canvasPointFromEvent`.
6. **Game state and systems**:
   - `resetGame()` initializes state; `update(dt)` advances the simulation (movement, firing, spawning, collisions, power-ups); `draw()` renders everything.
   - Power-ups (`maybeSpawnPowerUp`, `applyPowerUp`): `life` (red), `bomb` (amber), `weapon` (green). Weapons are `vulcan` and `laser`. Each weapon power-up raises the level up to 3; once at level 3, the next one switches to the other weapon and resets the level to 1.
   - Kill-chain combo multiplier: `addScore` / `breakChain`.
   - Stages: kills advance the stage, which changes the theme and triggers a boss wave with a health bar.
   - Bombs: `useBomb()` clears enemy bullets and damages bosses.
7. **Loop**: `loop(now)` is a `requestAnimationFrame` loop. `dt` is clamped to 50 ms. `trackPerf()` adapts a `quality` level (0 full, 1 medium, 2 low) when frame times are poor.
8. **Persistence**: `localStorage` only, under keys prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Every access should be wrapped so the game still works when storage is unavailable (private mode, blocked storage).

## Conventions

- **Single file.** Keep the game in `index.html` unless there is a clear reason to split it. Do not add a build system, framework, or external dependencies without asking.
- **No external network calls.** The page is self-contained. Do not add CDN scripts, fonts, or remote assets; the existing font stack is system-font based.
- **Keep the style.** The code uses `const`/`let`, arrow functions for callbacks, `'use strict'`, two-space indentation, and single quotes in JS. Match the surrounding code rather than reformatting.
- **Tune through the tables.** Balance changes (enemy HP, speed, spawn rates, boss HP) should be made in the config tables near the top of the script, not by hardcoding numbers into systems.
- **Respect the accessibility hooks.** Reduced motion (`skyfighter.reducedMotion`, also seeded from `prefers-reduced-motion`) dampens screen shake in `screenShake()` and hides flashes/pulses via `body.reduced-motion` CSS rules; `announce()` feeds the `srLive` ARIA live region. New visual effects should honor reduced motion, and new state changes that matter to players should call `announce()`.
- **Mobile first-class.** Any input change must keep touch controls working. Keep `touch-action: none` and the `preventDefault` calls on game-area touch handlers so the page does not scroll or zoom mid-game.
- **Frame-rate independence.** Game logic uses `dt` (seconds). Do not advance state per frame without scaling by `dt`.

## Git and branches

- Development branch for this session: `claude/gifted-tesla-7qzkzy`. Push there with `git push -u origin <branch>`.
- Commit messages should be short and imperative, with a body for anything non-trivial, matching the existing history (e.g. "Add Sky Fighter: ...").
- Do not open pull requests unless explicitly asked.
- Do not commit secrets or local config files.
