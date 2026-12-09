# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up that runs entirely in the browser. The whole game lives in one file, `index.html`: inline CSS (`<style>`), markup (HUD, overlay, touch controls), and one inline `<script>` that drives a `<canvas id="gameCanvas">`.

`README.md` is a stub (title only). There is no `package.json`, build step, bundler, test suite, linter, or external dependency. Do not add any of these unless asked.

## Running and testing

- Open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`).
- There are no automated tests. Verify changes by playing the game in a browser: start, fire, bomb, pause, change difficulty, mute, die, and game over. Check the phone layout and touch controls when touching the HUD, joystick, or input code.
- Use the existing `localStorage` keys (see below) to test persistence. Clear them to reset state.

## Code layout (`index.html`)

- **`<style>`** (top of file): all CSS. The HUD is a pill-style bar, and the overlay is a glassmorphic card. Reduced motion is handled by `body.reduced-motion` rules. Keep new styles here rather than adding stylesheets.
- **`<body>` markup**: `#gameCanvas`, `#overlay` (title / game-over card), `#stageBanner`, `#vignette`, `#flash`, HUD elements (`#score`, `#best`, `#mult`, `#weaponName`, `#weaponLvl`, `#hearts`, `#bombs`, `#bossBarWrap`), the `#touchControls` joystick and fire/bomb buttons, and the `#srLive` aria-live region.
- **`<script>`** is one IIFE-style block, organized by comment headers:
  - *Adaptive performance*: `trackPerf` lowers the render `quality` (0 full, 1 medium, 2 low) when frame time is high.
  - *Config tables*: `DIFFICULTIES` (spawn rates, enemy speed and fire chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE`, `THEMES` (sky palettes per stage, cycled), `ENEMY_TYPES` (grunt, interceptor, tank; `minStage` gates them), `BOSSES` (one per stage, cycled with `(stage - 1) % BOSSES.length`).
  - *Audio*: a lazily created Web Audio context (`ensureAudio`) with `beep`, `noiseBurst`, and a `sfx` table. Audio starts only after a user gesture.
  - *UI helpers*: `announce` (screen-reader text), `renderHearts`, `renderBombs`, `showComboPop`, `showStageBanner`, `screenShake`.
  - *Input*: keyboard (`keys`), joystick and fire/bomb buttons for touch, and mouse on the canvas (`mouseTarget`). `resize` scales the fixed 480×720 `BASE_W`/`BASE_H` playfield to fit the window (capped at 1.6×).
  - *Game state and loop*: spawning, weapons (Vulcan/Laser, 3 levels), bombs, bosses with an HP bar, combos and the kill-chain multiplier, power-ups, collisions, and `loop()` driven by `requestAnimationFrame`.

## Persistence

Settings and high score are stored in `localStorage` under these keys. Keep the names stable, because players' saved data depends on them:

| Key | Meaning |
| --- | --- |
| `skyfighter.bestScore` | High score (number) |
| `skyfighter.muted` | `'1'` when sound is muted |
| `skyfighter.difficulty` | `easy`, `normal`, or `hard` |
| `skyfighter.reducedMotion` | `'1'` or `'0'`; absent means follow the OS `prefers-reduced-motion` setting |

Every `localStorage` access should tolerate failure (private mode or blocked storage). Do not make gameplay depend on it.

## Conventions

- **Single file.** Keep the game self-contained in `index.html`. Do not split out JS or CSS files, and do not load external scripts, fonts, or CDNs.
- **No dependencies.** Use the Canvas 2D API, Web Audio, and plain DOM APIs only.
- **Keep the existing style**: 2-space indentation, single quotes in JS, `const` by default, comment headers (`// ---------- Name ----------`) to separate sections.
- **Tune through the config tables** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coding numbers in the loop.
- **Preserve accessibility hooks**: the `aria-live` announcements, `prefers-reduced-motion` handling (`reducedMotion` flag and `body.reduced-motion` class), and the touch-friendly controls.
- **Preserve mobile behavior.** The page uses `viewport-fit=cover` and a fixed-aspect canvas scaled to the window. Test in a narrow viewport after layout or input changes.
- **Performance matters at 60 fps.** Avoid allocating objects or arrays per frame in the hot loop, and respect the `quality` levels when adding visual effects.

## Git workflow

- Develop on the branch assigned for the session (currently `claude/gifted-tesla-lvczcb`). Do not push to other branches without permission.
- Do not open a pull request unless explicitly asked.
- Commit messages in this repo use a short imperative subject, followed by a bulleted body describing the change, as in the existing `Add Sky Fighter` commit.
