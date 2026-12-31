# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

**Sky Fighter** is a Raiden-style vertical shoot-'em-up built as a single self-contained HTML5 canvas game.

- `index.html` — the entire game: markup, CSS (in a `<style>` block), and JavaScript (one inline `<script>` starting around line 422, wrapped in an IIFE).
- `README.md` — minimal; currently just the repo title.

There is no build step, package manager, bundler, or test suite. Do not add one unless asked.

## Running and verifying

- Open `index.html` directly in a browser, or serve the directory with any static server.
- Verify changes by playing the game in a browser. There are no automated tests to run.
- Test all input paths when touching controls: keyboard (arrows/WASD, Space, P/Escape, X/Shift), mouse (move and hold to fire on the canvas), and touch (`#moveZone` joystick, `#fireBtn`, `#bombBtn`, `#pauseBtn`).

## Architecture inside `index.html`

Everything lives inside one IIFE. Key areas, in roughly the order they appear:

- **Config constants:** `DIFFICULTIES` (easy/normal/hard: spawn rates, enemy speed, shoot chance, lives, bombs, boss HP multiplier), `KILLS_PER_STAGE` (18), `THEMES` (six sky palettes, one per stage), `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES` (six bosses, cycled by stage), `BOSS_PATTERNS` (bullet patterns).
- **Persistence:** `localStorage` keys prefixed `skyfighter.` — `bestScore`, `muted`, `difficulty`, `reducedMotion`. Keep these keys stable; changing them wipes player data.
- **Audio:** Web Audio API synthesis (`beep`, `noiseBurst`, `sfx.*`). No audio files. Respects the mute toggle.
- **Adaptive quality:** `trackPerf` drops render quality (0 full → 2 low) when frame time stays high.
- **Game state:** `resetGame`, `update(dt)`, `draw()`, and the `loop(now)` requestAnimationFrame driver. Logic and drawing are separate; keep it that way.
- **Weapons:** `fireWeapon` — `vulcan` (spread) or `laser`, each with power levels 1–3. Weapon power-ups raise the level, then switch weapon type at max.
- **Power-ups:** `applyPowerUp` — `life`, `bomb`, `weapon`.
- **Bombs:** `useBomb` clears the screen and damages bosses.
- **Scoring:** `addScore` with a kill-chain multiplier (`breakChain` resets it).
- **Stages and bosses:** stages advance every `KILLS_PER_STAGE` kills; `spawnBoss` / `updateBoss` / `killBoss` run the boss fights.
- **Input:** `keys` map from `keydown`/`keyup` using `e.code`; virtual joystick and pointer handlers for touch.
- **Accessibility:** a screen-reader live region (`announce`) and a reduced-motion toggle that also respects `prefers-reduced-motion`.

## Controls (for reference when editing input)

| Action | Keyboard | Mouse | Touch |
| --- | --- | --- | --- |
| Move | Arrows / WASD | Mouse move over canvas | `#moveZone` joystick |
| Fire | Space (hold) | Mouse button held | `#fireBtn` (hold) |
| Smart bomb | X or Shift | — | `#bombBtn` |
| Pause | P or Escape | — | `#pauseBtn` |

## Conventions

- Keep the game as a single file unless the user asks for a restructure.
- Use plain JavaScript and the existing style: `const`/`let`, arrow functions for callbacks, no frameworks or new dependencies.
- Put tunable numbers in the config constants at the top of the script rather than inlining them.
- Preserve the mobile-first layout: the canvas scales via `resize()` against `BASE_W` × `BASE_H` (480 × 720), and the HUD must stay readable at small sizes.
- Don't remove the reduced-motion or screen-reader hooks when changing effects.
- Commit messages: short imperative summary, with a body for gameplay or behavior changes.

## Git

- Development branch for this work: `claude/gifted-tesla-mpm4h2`. Push there; don't push to other branches without permission.
- Don't open a pull request unless explicitly asked.
