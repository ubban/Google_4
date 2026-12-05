# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small static web project. Its only app is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser on a 2D canvas.

- `index.html` is the entire game: inline CSS (`<style>`), markup, and one inline IIFE (`<script>`, roughly lines 422 to the end) with all game logic.
- `README.md` is a placeholder (`# Google_4`) and has no setup instructions.

There is no `package.json`, bundler, framework, test suite, linter, or CI config. Do not add any of these unless the user asks.

## Running and verifying

- Open `index.html` directly in a browser. No server or install step is required.
- To check a change, load the page in a browser and play through the affected feature. Tests cannot cover the game loop here.
- For automated checks, Playwright is available in the cloud environment. Use the preinstalled Chromium and do not run `playwright install`.
- Before finishing, confirm the page still loads without console errors and that the changed behavior works on both desktop (keyboard and mouse) and touch layouts.

## Code layout inside `index.html`

The script is organized by section comments (for example `// ---------- Input ----------`). Keep new code in the matching section.

- **Persistence:** `localStorage` keys are prefixed `skyfighter.` (`bestScore`, `muted`, `difficulty`, `reducedMotion`). Keep the prefix for new keys, and wrap storage reads and writes so the game still works when storage is unavailable.
- **Difficulty:** `DIFFICULTIES` sets spawn rates, enemy speed and fire chance, lives, starting bombs, and boss HP multiplier for `easy`, `normal`, and `hard`.
- **Enemies and bosses:** `ENEMY_TYPES` lists enemy kinds with a `minStage` gate. `BOSSES` lists boss designs, which cycle by stage as `(stage - 1) % BOSSES.length`. Boss attacks are defined in `BOSS_PATTERNS`, and `updateBoss` drives them with a telegraph before each attack.
- **Stages:** a stage ends after `KILLS_PER_STAGE` kills. The boss then spawns, and defeating it increments `stage`.
- **Power-ups:** `maybeSpawnPowerUp` drops `life`, `bomb`, or `weapon` pickups. `applyPowerUp` applies them. Weapons are `vulcan` and `laser`, each with levels 1 to 3. Collecting a weapon pickup at level 3 switches weapon type and resets the level to 1.
- **Input:** keyboard (arrows or WASD to move, Space to fire, X or Shift for a bomb, P or Esc to pause), mouse (move to steer, click to fire), and touch (a left-side joystick, plus on-screen FIRE and BOMB buttons). Keep these in sync with the on-screen `#controlsHint` text.
- **Audio:** `sfx` is built from Web Audio helpers (`beep`, `noiseBurst`). The mute toggle is persisted.
- **Accessibility:** the reduced-motion toggle controls screen shake, flashes, and pulses. Announcements go through `#srLive`. Preserve both when adding effects.
- **Rendering:** the canvas uses a fixed logical size (`BASE_W` 480 by `BASE_H` 720) scaled by `resize()`. Keep game coordinates in these units.

## Conventions

- Keep the project as a single self-contained HTML file unless the user asks for a split. Add CSS to the existing `<style>` block and JavaScript to the existing IIFE.
- Use plain ES2017-style JavaScript (`const`/`let`, arrow functions, template strings). Do not add external CDN dependencies without asking.
- Preserve the mobile viewport meta and `touch-action: none` on the game canvas. The game is meant to be playable on phones.
- Use `camelCase` for JavaScript identifiers, element IDs, and CSS class names (the existing code does this, e.g. `.diffBtn`, `#bossBarWrap`). Match the style of the surrounding code.
- Put tuning values (spawn rates, HP, timings) in the existing constant objects instead of hard-coding them in logic.

## Git workflow

- Develop on the branch assigned for the session, currently `claude/gifted-tesla-3nh35y`. Push only to that branch unless the user says otherwise.
- Commit only when asked or when the session instructions say to. Write clear, present-tense commit messages.
- Do not open a pull request unless the user explicitly asks for one.
- Do not commit secrets or local environment files.
