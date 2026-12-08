# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a single-page browser game, **Sky Fighter**: a Raiden-style vertical shoot-'em-up with weapon switching, smart bombs, stages, and bosses.

The entire game is one self-contained file, `index.html` (~1,670 lines): inline CSS in a `<style>` block, markup in `<body>`, and one IIFE-wrapped `<script>` block (starts around line 422). There is no build step, no bundler, no package manager, and no test suite. `README.md` is a one-line title.

## Repository layout

| Path         | Purpose                                                        |
|--------------|----------------------------------------------------------------|
| `index.html` | The whole game: markup, styles, and logic                      |
| `README.md`  | Minimal project title                                          |
| `CLAUDE.md`  | This file                                                      |

Git history: `Initial commit` → `Add Sky Fighter: Raiden-style vertical shoot-em-up game`.

## Running the game

No build is required. Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/
```

Chromium headless can be used for automated checks (see the environment's Playwright notes).

## Architecture of `index.html`

Top-level layout of the script, in order of appearance:

1. **Persistence keys** — `localStorage` keys are namespaced `skyfighter.*`: `bestScore`, `muted`, `difficulty`, `reducedMotion`. Every `localStorage` access should tolerate being unavailable (private mode, blocked storage).
2. **Accessibility helpers** — `announce()` writes to the `#srLive` `aria-live` region; `body.reduced-motion` disables screen shake, flashes, and pulses.
3. **Adaptive performance** — `trackPerf()` samples frame times and steps a `quality` level (0 full, 1 medium, 2 low) to keep frame rate up.
4. **Tuning tables** — the main knobs for game balance:
   - `DIFFICULTIES` (`easy` / `normal` / `hard`): spawn cadence, enemy speed, enemy fire chance, starting `lives` and `bombs`, boss HP multiplier.
   - `KILLS_PER_STAGE` (18) and `THEMES` (six sky palettes, one per stage, cycling).
   - `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`) with `minStage` gating.
   - `BOSSES` (six bosses: VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN) with colors and `hpMul`.
5. **Audio** — Web Audio synthesis only (`ensureAudio()`, `beep()`, `noiseBurst()`); there are no audio asset files. Audio is created lazily on the first user gesture.
6. **Canvas sizing** — `BASE_W = 480`, `BASE_H = 720` logical resolution, scaled to fit the window (capped at 1.6×) by `resize()`.
7. **Input** — keyboard, touch joystick plus FIRE/BOMB buttons, and mouse. See *Controls* below.
8. **Game state and loop** — `resetGame()` creates the `player` object (weapon `vulcan`, level 1) and sets `lives`/`maxLives` and `bombCount`/`maxBombs` from the chosen difficulty; `update(dt)` advances the simulation; drawing helpers (`drawPlane`, `drawBossShip`, and others) render each frame; the loop is driven by `requestAnimationFrame`.
9. **Weapons and bullets** — `fireWeapon()` implements `vulcan` and `laser`. `applyPowerUp()` handles pickups (`life`, `bomb`, `weapon`); each weapon pickup raises `player.level` from 1 to 3, and once at level 3 it switches between `vulcan` and `laser` and resets the level to 1.
10. **Boss patterns** — `BOSS_PATTERNS` is an array of bullet-pattern functions (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`). `updateBoss()` and `killBoss()` manage boss phases.

Bosses and their patterns are defined in code rather than data, so adding one means editing both `BOSSES` and `BOSS_PATTERNS`.

## Controls

| Action          | Keyboard                                  | Touch / mouse                   |
|-----------------|-------------------------------------------|---------------------------------|
| Move            | Arrow keys or `WASD`                      | Left-side joystick / mouse move |
| Fire            | `Space` (hold)                            | FIRE button / mouse button      |
| Smart bomb      | `X`, `Shift`                              | BOMB button                     |
| Pause           | `P` or `Escape`                           | Pause button (⏸)                |
| Mute            | Mute button (🔊)                          | Mute button                     |
| Reduced motion  | Motion button (🎆)                        | Motion button                   |

## Conventions

- **Single file.** Keep the game in `index.html` unless there is a clear reason to split it. Do not introduce a bundler, framework, or npm dependencies without the user asking.
- **No external assets.** Graphics are drawn with canvas primitives and audio is synthesized. Keep it that way; the favicon is an inline SVG data URI.
- **Reuse the palette.** Colors are hard-coded hex values in the tuning tables; reuse the existing hues for new enemies or bosses rather than adding unrelated ones.
- **Preserve accessibility hooks.** New on-screen feedback should respect `reducedMotion` and, where it conveys game state, call `announce()`.
- **Preserve mobile support.** The layout uses `touch-action: none`, `viewport-fit=cover`, and `env(safe-area-inset-*)`. Verify changes at phone width.
- **Script style.** Plain modern JavaScript (`const`/`let`, arrow functions), semicolons used, and the IIFE wrapper kept so nothing leaks to `window`.

## Making changes

- Read the relevant section before editing; the file is large and sections are tightly coupled through shared globals (`player`, `enemies`, `bullets`, `stage`, `score`, and others).
- Balance changes usually belong in the tuning tables at the top of the script, not in the update logic.
- After editing, open the page in a browser and confirm at least: the title screen renders, a game starts, firing and bombing work, and the console shows no errors.
- There are no automated tests or linters configured. Say so explicitly in summaries rather than implying verification that did not happen.

## Git workflow

- Develop on the branch assigned to this session (currently `claude/gifted-tesla-4wvocz`).
- Commit and push only when asked. Do not open pull requests unless explicitly requested.
- Do not commit local or secret files.
