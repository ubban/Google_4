# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only real content is **Sky Fighter**, a
Raiden-style vertical shoot-em-up written as a single-page HTML5 canvas game.

| File         | Purpose                                                                 |
|--------------|-------------------------------------------------------------------------|
| `index.html` | The entire game: CSS (`<style>`, lines 10–359), markup (lines 361–421), and JS (`<script>`, from line 422). |
| `README.md`  | Placeholder. It currently has only a title and a stray timestamp line.  |

There is no build step, no package manager, no bundler, no framework, and no test suite.
There is no `package.json`. Do not invent npm scripts or test commands. If you add tooling,
document it here in the same change.

## Running the game

Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/
```

## Code layout inside `index.html`

- **Styles**: one `<style>` block in `<head>`. The HUD is pill-style with heart lives, and the
  overlay is a glassmorphic card.
- **Markup**: `#container` holds `#hud`, `#bossBarWrap`, `#topBar` (mute, reduced-motion,
  pause), `#touchControls` (joystick zone, FIRE, BOMB), and `#overlay` (start card, stats, difficulty).
- **Script**: one IIFE (`(function () { ... })()`). Everything is closed over, so nothing is
  exposed on `window`. Keep new code inside that IIFE unless there is a clear reason not to.

Key sections of the script, in the order they appear:

1. **Persistence keys**: `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`,
   `skyfighter.reducedMotion` (localStorage).
2. **Tuning tables**: `DIFFICULTIES` (spawn rate, enemy speed, shot chance, lives, bombs, boss HP
   multiplier), `KILLS_PER_STAGE`, `THEMES` (per-stage sky palettes), `ENEMY_TYPES`, `BOSSES`.
3. **Audio**: a lazily created `AudioContext` (`ensureAudio`), with `beep` and `noiseBurst`
   helpers. Sound effects are gated on the mute setting.
4. **Input**: keyboard (`keys[e.code]`), mouse on the canvas, and touch joystick plus buttons.
   Keyboard and joystick input take priority over each other when active.
5. **Game state and loop**: `resetGame`, `update(dt)`, `draw()`, and `loop(now)`, driven by
   `requestAnimationFrame`. `resize()` scales a fixed `BASE_W × BASE_H` (480 × 720) logical canvas.
6. **Weapons and patterns**: the Vulcan/Laser weapon system with 3 power levels (`fireWeapon`,
   `applyPowerUp`) and boss attack patterns (`BOSS_PATTERNS`, `fire*` helpers, `updateBoss`).
7. **Scoring**: a kill-chain multiplier (`addScore`, `breakChain`).
8. **Accessibility**: `announce()` writes to the `#srLive` region. Reduced-motion mode disables
   screen shake, flash, and pulse.

### Controls (as implemented)

- Move: mouse, Arrow keys, or WASD. Fire: Space or hold mouse. Bomb: X or Shift.
- Pause: P or Escape.
- Touch: drag in the left zone to fly, tap FIRE, tap BOMB.

## Conventions

- **Keep it a single file** unless the user asks for a split. Do not add build tooling,
  frameworks, or external dependencies without being asked.
- **Match the existing style**: 2-space indentation, single quotes in JS, `const` by default,
  arrow functions for callbacks, and `function` declarations for named helpers.
- **Balance and tuning changes belong in the tables.** Prefer editing `DIFFICULTIES`, `BOSSES`,
  `ENEMY_TYPES`, or `THEMES` over hard-coding numbers in the update loop.
- **Respect the reduced-motion and mute settings** when adding any new visual effect or sound.
- **Keep touch and keyboard parity.** A new action needs both a keyboard binding and a touch
  control, and its binding should be listed in `controlsHint` in the overlay markup.
- **Persist only through the `skyfighter.*` keys.** Wrap any new storage access in `try`/`catch`,
  since storage can be unavailable (private windows, blocked site data). The existing
  `localStorage` reads and writes are not wrapped yet, so they are a good place to start.
- Do not add personal data, credentials, or environment-specific values to the repository.

## Verifying changes

There is no automated test suite. Verify by hand:

1. Open `index.html` in a browser (or serve it as shown above) and check the browser console for errors.
2. Start a game at each difficulty and confirm the HUD, score, lives, and bombs update.
3. Check pause, mute, and reduced-motion toggles, and that the best score persists across a reload.
4. For touch changes, test with a touch emulator at phone width. The canvas must scale without
   horizontal page scroll.

If you change the boss patterns or the stage progression, play at least one full stage transition
and one boss fight.

## Git

- Develop on the branch the session specifies (currently `claude/gifted-tesla-nr45ns`).
- Commit messages in this repo use a short imperative subject, optionally followed by a bullet
  list of details, as in the existing `Add Sky Fighter` commit.
- Do not open a pull request unless the user explicitly asks for one.
