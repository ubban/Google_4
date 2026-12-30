# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small, single-file web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up written as a self-contained HTML5 canvas game.

- `index.html` (~1,670 lines): the entire game. Inline `<style>`, markup, and one IIFE-wrapped `<script>`. No build step, no dependencies, no frameworks.
- `README.md`: a one-line title. Nothing else.
- No `package.json`, test suite, linter, or CI configuration exists yet.

## Running the project

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000
```

There is no build, install, or test command. To verify a change, load the page and play it. Playwright with the pre-installed Chromium works for scripted checks.

## Layout of `index.html`

- **`<style>`**: HUD pills, hearts and bombs, overlay card, boss health bar, touch controls, vignette and flash effects, stage banner animation, and `body.reduced-motion` overrides.
- **Markup**: `#container` wraps `<canvas id="gameCanvas">`, a HUD (`#hud`), an overlay (`#overlay`) with difficulty buttons (`.diffBtn`) and `#startBtn`, a boss bar (`#bossBarWrap`), touch controls (`#touchControls`), and an `aria-live` region (`#srLive`).
- **`<script>`** (one IIFE, `'use strict'`), in order:
  1. DOM lookups and `STORAGE_*` keys (`skyfighter.*` in `localStorage`).
  2. Adaptive quality: `trackPerf` steps `quality` (0 full, 1 medium, 2 low) from average frame time.
  3. Tuning tables: `DIFFICULTIES`, `KILLS_PER_STAGE`, `THEMES`, `ENEMY_TYPES`, `BOSSES`.
  4. Audio: `ensureAudio`, `beep`, `noiseBurst`, with `EXPLODE_SFX` mapping.
  5. HUD and feedback helpers: hearts, bombs, combo pops, stage banner, screen shake.
  6. Input: keyboard (`keys`), joystick, and pointer or touch fire.
  7. Game state: `resetGame`, `update(dt)`, `draw()`, and spawn helpers.
  8. Weapons and power-ups: `fireWeapon`, `applyPowerUp`, `useBomb`.
  9. Bosses: `BOSS_PATTERNS` (an array of attack-pattern arrays per boss), `updateBoss`, `killBoss`.
  10. `loseLife`, `endGame`, `togglePause`, and the `loop(now)` RAF loop. `dt` is clamped to 0.05 s.

## Game design reference

- **Controls**: arrow keys or WASD to move, Space to fire, `X` or Shift to use a bomb, `P` or Escape to pause. Mouse moves the ship to the cursor and click fires. Touch devices get a drag-to-fly zone plus FIRE and BOMB buttons.
- **Difficulty** (`DIFFICULTIES`): easy, normal (default), and hard. They set spawn rate, enemy speed, enemy shot chance, starting lives and bombs, and boss HP multiplier.
- **Stages**: each stage needs `KILLS_PER_STAGE` (18) kills, then a boss fight. Stages cycle through `THEMES` for the sky palette.
- **Enemies**: `grunt` (stage 1+), `interceptor` (stage 1+, weaves), `tank` (stage 2+, 4 HP).
- **Bosses**: six in `BOSSES`, each with its own palette, HP multiplier, and pattern list in `BOSS_PATTERNS`.
- **Weapons**: `vulcan` and `laser`, each with 3 power levels. Weapon power-ups toggle the weapon type or raise its level.
- **Power-ups**: `life`, `bomb`, and `weapon`. Bombs clear the screen and damage bosses.
- **Score**: kill points are multiplied by a kill-chain combo (`addScore`, `breakChain`).
- **Persistence**: best score, mute, difficulty, and reduced-motion preference are stored in `localStorage`. Reduced motion defaults to the `prefers-reduced-motion` media query when no preference is saved.

## Conventions

- Keep the game in one self-contained file unless the user asks for a split. Don't add a bundler or framework without asking.
- Use the existing tuning tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`) for balance changes rather than hard-coding numbers in the update loop.
- Respect the `STORAGE_*` key names. Changing them silently resets players' saved data.
- Preserve accessibility hooks: the `aria-live` announcer (`announce`), reduced-motion handling, and keyboard controls.
- Keep the 480×720 base canvas (`BASE_W`, `BASE_H`) and the `resize()` scaling logic working on both desktop and mobile.
- Respect `dt` clamping and the frame-time adaptive quality when adding per-frame effects, so low-end devices stay playable.
- Prefer small, targeted edits to `index.html`. The file is large, so search for the function or table you need instead of reading it whole.

## Git workflow

- Development branch for this session: `claude/gifted-tesla-i03yxr`. Push there, and don't push to other branches without explicit permission.
- Commit messages should describe the gameplay or code change, not just the file touched.
- Don't open pull requests unless the user asks.

## Known gaps

- No automated tests, linting, or formatting tools are configured.
- No `package.json` or dependency manifest.
- The README is a placeholder.

Update this file when the project structure, tooling, or core conventions change.
