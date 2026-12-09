# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, dependency-free browser game: **Sky Fighter**, a Raiden-style vertical shoot-'em-up with weapon upgrades, smart bombs, multi-phase stage bosses, and adaptive performance scaling.

The entire game lives in a single file, `index.html` (~1,670 lines): inline CSS, inline markup, and one inline `<script>` block. There is no build step, no package manager, no bundler, and no test suite.

| File        | Purpose                                      |
|-------------|----------------------------------------------|
| `index.html`| The complete game (HTML + CSS + JS)          |
| `README.md` | Placeholder title only                       |
| `CLAUDE.md` | This file                                    |

## Running and verifying

- **Run:** open `index.html` directly in a modern browser. No server is required.
- **Verify changes:** there are no automated tests or linters. Load the page, click **Start Game**, and exercise the area you changed. For layout changes, check both a desktop viewport and a phone-sized viewport (the UI supports touch controls).
- **Headless checks:** if a scripted check is needed, a Playwright script can load `file:///.../index.html`, read console errors, and take screenshots. Use the pre-installed Chromium; do not reinstall Playwright.

## Controls

| Action        | Keyboard                          | Touch / mouse                     |
|---------------|-----------------------------------|-----------------------------------|
| Move          | Arrow keys or `W` `A` `S` `D`     | Left-side joystick zone; mouse pointer over the canvas |
| Fire          | Hold `Space`                      | Hold **FIRE** button (or mouse button down on it) |
| Smart bomb    | `X` or either `Shift`             | **BOMB** button                   |
| Pause         | `P` or `Escape`                   | Pause button (`#pauseBtn`)        |
| Mute          | —                                 | Mute button (`#muteBtn`)          |
| Reduced motion| —                                 | Motion button (`#motionBtn`)      |

`Space` has its default action prevented on keydown so the page does not scroll.

## Code architecture (inside `index.html`)

The script is organized into commented sections, roughly in this order. Keep new code in the matching section, and keep section headers in the same `// ---------- Name ----------` style.

1. **Storage keys and helpers** (`STORAGE_*`, `announce`): persisted values use `localStorage` under the `skyfighter.*` prefix (`bestScore`, `muted`, `difficulty`, `reducedMotion`).
2. **Adaptive performance** (`quality`, `trackPerf`): frame timing drops the render quality level (0 full, 1 medium, 2 low) when the frame rate sags.
3. **Tuning data**:
   - `DIFFICULTIES`: `easy` / `normal` / `hard`, controlling spawn rate, enemy speed, shooting chance, starting lives and bombs, and boss HP multiplier.
   - `KILLS_PER_STAGE` (18): kills needed to advance a stage.
   - `THEMES`: six sky palettes that cycle with stage.
   - `ENEMY_TYPES`: `grunt`, `interceptor` (weaving), `tank` (4 HP, stage 2+).
   - `BOSSES`: six bosses (VANGUARD, BEHEMOTH, SPECTER, DREADNOUGHT, WRAITH, TITAN), each with colors and an HP multiplier.
   - `BOSS_PATTERNS`: per-boss arrays of bullet-pattern functions (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`).
4. **Audio**: a WebAudio synthesizer (`ensureAudio`, `beep`, `noiseBurst`). No audio files are loaded. The audio context is created lazily on the first user gesture.
5. **HUD**: hearts, bombs, weapon, multiplier, and stage banners. These are rendered with DOM updates, not on the canvas.
6. **Canvas sizing** (`BASE_W = 480`, `BASE_H = 720`, `resize`): the game uses a fixed logical resolution scaled to fit the viewport.
7. **Input**: keyboard state map (`keys`), a virtual joystick (`joystickStart/Move/End`), fire and bomb buttons, and mouse/pointer position mapping (`canvasPointFromEvent`).
8. **Game state**: globals such as `score`, `lives`, `stage`, `kills`, `chain`, `multiplier`, and the `player`, `bullets`, `enemies`, `enemyBullets`, and power-up arrays. `resetGame()` restores the initial state.
9. **Entities and combat**: spawning (`spawnEnemy`, `spawnBoss`, `maybeSpawnPowerUp`), weapons (`fireWeapon`, with vulcan and laser types and up to level 3), scoring and combo chains (`addScore`, `breakChain`), bombs (`useBomb`), and boss logic (`updateBoss`, `killBoss`).
10. **Update and draw**: `update(dt)` runs game logic, `draw()` renders the canvas, and `loop(now)` drives both through `requestAnimationFrame`. `dt` is in seconds.
11. **Game flow**: `loseLife`, `endGame`, `togglePause`.

Power-ups are `life`, `bomb`, and `weapon`. Each weapon power-up raises the weapon level up to 3; the next one after that switches between `vulcan` and `laser` and resets the level to 1. Stage themes cycle with `(stage - 1) % THEMES.length`.

## Conventions

- **Single-file, zero-dependency.** Do not add external scripts, stylesheets, fonts, or image/audio assets unless the user asks for it. Prefer inline SVG data URIs for icons (as the existing favicon does) and WebAudio for sound.
- **Keep the fixed logical resolution.** Gameplay coordinates are based on `BASE_W` × `BASE_H`. Scale with `resize()` rather than changing the coordinate system.
- **Tune through the data tables.** Difficulty, enemy, boss, and theme balance changes should go in `DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`, and `THEMES`, not in hard-coded values inside update logic.
- **Defensive storage access.** Reads from `localStorage` should tolerate being unavailable (private browsing, blocked storage) and fall back to defaults.
- **Preserve touch support.** Changes to input handling must keep the joystick and on-screen buttons working alongside the keyboard. Buttons call `preventDefault` on touch events, and `touch-action: none` is set on the page.
- **Respect reduced motion.** Screen shake, flashes, and pulse animations are gated by the reduced-motion setting; new effects of that kind should be gated the same way.
- **Keep the mobile layout working.** The viewport meta disables user scaling; check HUD wrapping and button placement at narrow widths.

## Git

- Development branch for this work: `claude/gifted-tesla-ts8fm5`.
- Commit history is short (`Initial commit`, then `Add Sky Fighter…`). Use imperative, descriptive commit subjects.
