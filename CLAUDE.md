# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only app is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser. The whole game lives in one file, `index.html` (~1,670 lines: inline `<style>`, markup, and one inline `<script>` IIFE). There are no external assets, no build step, and no dependencies. Audio is synthesized with WebAudio.

Files:
- `index.html`: the game (HTML, CSS, JS).
- `README.md`: a one-line title.
- `CLAUDE.md`: this file.

## Running the game

No build or install is needed. Open the file directly, or serve the directory with any static server:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/index.html
```

There is no test suite, linter, or package manifest in the repo. Verify changes by playing the game in a browser. For changes to logic, add a focused check or describe the manual steps you ran.

## Architecture of `index.html`

Everything below is inside a single `<script>` IIFE. Sections are marked with `// ---------- Name ----------` comments.

- **Storage keys**: `STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, and `STORAGE_REDUCED` use the `skyfighter.*` prefix in `localStorage`. Keep that prefix if you add keys.
- **Adaptive performance** (`trackPerf`): averages the last 45 frame times and steps a `quality` level (0 full, 1 medium, 2 low) up or down.
- **Audio** (`ensureAudio`, `beep`, `noiseBurst`): WebAudio synth. Audio must be initialized from a user gesture; call `ensureAudio()` in input handlers that start sound.
- **Difficulty** (`DIFFICULTIES`): `easy`, `normal`, and `hard` set spawn rate, enemy speed, enemy fire chance, lives, bombs, and boss HP multiplier. `setDifficulty` applies the choice.
- **Stages and themes** (`KILLS_PER_STAGE`, `THEMES`): a stage advances after a fixed number of kills and cycles through the `THEMES` palettes.
- **Enemies and bosses** (`ENEMY_TYPES`, `BOSSES`, `spawnEnemy`, `spawnBoss`): enemy stats are data-driven. Each boss has a pattern set in `BOSS_PATTERNS` (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`) run by `updateBoss`.
- **Input** (`keydown`/`keyup` and the joystick, mouse, and touch handlers):
  - Keyboard: arrow keys or WASD move, Space fires, `X` or Shift drops a bomb, `P` or Escape pauses.
  - Mouse: the plane glides toward the pointer while it hovers the canvas.
  - Touch: joystick on the left, fire and bomb buttons on screen.
  - Keyboard and joystick input take priority over mouse steering.
- **Game state** (`resetGame`, `update`, `draw`, `loop`): `update(dt)` advances logic and `draw()` renders. `loop(now)` is the `requestAnimationFrame` driver. Keep logic in `update` and rendering in `draw`.
- **Power-ups and weapons** (`maybeSpawnPowerUp`, `applyPowerUp`, `fireWeapon`): weapons include `VULCAN` and `LASER`, and there is a weapon level.
- **Lifecycle** (`loseLife`, `endGame`, `togglePause`, `killBoss`): game-over and pause flow.
- **Canvas sizing** (`resize`): the logical play field is `BASE_W` x `BASE_H` = 480 x 720, scaled to fit the viewport.
- **Accessibility**: `announce()` writes to a live region for screen readers. A reduced-motion setting, which defaults to the `prefers-reduced-motion` media query, disables screen shake and similar effects.

## Conventions

- Keep the game self-contained in `index.html`. Do not add a build step, package manager, or external script/CSS dependency without asking first. The only external resource so far is the inline SVG favicon.
- Preserve the existing style: 2-space indentation, single quotes in JavaScript, `const` by default, and small named functions grouped under the section comments above.
- Tune gameplay through the data tables (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `THEMES`) rather than hard-coded numbers scattered through `update`.
- Keep the mobile layout working. The page uses `touch-action: none`, safe-area insets, and `clamp()` font sizes. Check phone-width behavior after UI or HUD changes.
- Do not add persistence beyond the `skyfighter.*` `localStorage` keys without a reason. Wrap new storage reads and writes in try/catch, because storage can be blocked in private windows.
- Keep user-visible text and HUD labels consistent with the existing naming (for example `VULCAN`, `LASER`, and the boss names).

## Git and workflow

- Develop on the branch designated for this session (currently `claude/gifted-tesla-y68ppu`). Push with `git push -u origin <branch>`.
- Do not open a pull request unless the user asks for one.
- Commit messages should be short and imperative, in the style of the existing history (for example `Add Sky Fighter: ...`).
