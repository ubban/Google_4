# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`Google_4` is a small, dependency-free web project containing a single game:
**Sky Fighter**, a Raiden-style vertical shoot-'em-up rendered on an HTML5 `<canvas>`.

- `index.html` — the entire game: markup, CSS (`<style>`), and JavaScript (`<script>`) in one file (~1,670 lines).
- `README.md` — a placeholder title only.

There is no build step, package manager, test suite, linter, or CI configuration. No external scripts,
stylesheets, or fonts are loaded; the only resource is an inline SVG favicon.

## Running and verifying

- Run it by opening `index.html` directly in a browser, or serve the directory with any static server
  (e.g. `python3 -m http.server`) and visit it.
- No automated tests exist. Verify changes by playing the game in a browser: start a game, exercise
  keyboard and touch controls, pause/resume, use a bomb, collect power-ups, reach a stage boss, and
  check the game-over screen and best-score persistence.
- Check both desktop and phone-sized viewports. The layout and touch controls are designed for mobile too.

## Code structure (`index.html`)

- **Markup**: `#hud` (score, best, multiplier, weapon, hearts, bombs), `#bossBarWrap`, `#comboPop`,
  `#stageBanner`, `#topBar` (mute / reduced-motion / pause buttons), `#touchControls` (joystick and
  FIRE/BOMB buttons), and `#overlay` (title card, difficulty buttons, Start button, controls hint).
- **Script**: one `(function () { 'use strict'; ... })();` IIFE. Nothing is exposed on `window`
  and there are no modules. Keep new code inside this scope unless there is a clear reason not to.
- **Sections** are marked with `// ---------- Name ----------` comments. The main ones are:
  - Adaptive performance (`quality` 0–2, lowered automatically when frame time is high).
  - Tuning tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES` (sky palettes, indexed by stage and cycled),
    `ENEMY_TYPES` (`grunt`, `interceptor`, `tank`), and `BOSSES` (six designs; the boss for stage `n` is
    `BOSSES[(n - 1) % 6]`, with HP scaling by stage and difficulty).
  - Audio: `ensureAudio`, `beep`, `noiseBurst`, and named SFX. Audio is created lazily on the first user gesture.
  - Game state and flow: `resetGame`, `update(dt)`, `draw()`, `loop(now)`, `loseLife`, `endGame`, `togglePause`.
  - Weapons and power-ups: `fireWeapon` (Vulcan/Laser, 3 levels each), `useBomb`, `applyPowerUp`
    (`life`, `bomb`, `weapon`).
  - Bosses: `BOSS_PATTERNS` (radial, aimed spread, columns, spiral, cross, homing, double ring),
    `updateBoss`, `killBoss`.
  - Input: keyboard (`keys` map keyed by `KeyboardEvent.code`), mouse/pointer steering and fire,
    and a touch joystick with on-screen buttons.
- **Game loop**: `requestAnimationFrame(loop)` calls `update(dt)` then `draw()` while running and not paused.
  `dt` is clamped to 50 ms so tab switches don't cause large jumps.

## Conventions

- **Persistence**: `localStorage` keys are namespaced `skyfighter.*` (`bestScore`, `muted`,
  `difficulty`, `reducedMotion`). Every access must tolerate storage being unavailable or cleared.
  Keep the namespace when adding keys.
- **Reduced motion**: respect `prefers-reduced-motion` and the in-game toggle. Screen shake, hit flash,
  and the low-health vignette pulse are all gated by the `reducedMotion` flag and `reduced-motion` body class.
- **Accessibility**: announce important state changes (stage start, boss warning, game over) through the
  `announce()` helper, which writes to the `#srLive` live region. Buttons need `title` or visible labels.
- **Difficulty**: tune behavior through the `DIFFICULTIES` table and the constants near it rather than
  hard-coding numbers in the update logic.
- **Styling**: CSS lives in the `<style>` block in `<head>`. Prefer adding classes there over inline styles.
- **Rendering**: canvas coordinates use `BASE_W` × `BASE_H` (480 × 720), scaled by `resize()`. Preserve that
  logical space when changing drawing code.
- **Randomness**: gameplay uses `Math.random()` directly. Nothing depends on a seeded RNG, so don't add
  code that assumes reproducible runs.
- Keep the project dependency-free and single-file unless the user asks otherwise.

## Git and workflow

- Default development branch for this checkout: `claude/gifted-tesla-ctzoo7`.
- Commit messages in this repo are short imperative summaries followed by a body that describes the
  player-facing changes (see the `Add Sky Fighter` commit for the style).
- Do not open pull requests unless explicitly asked.
