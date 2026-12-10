# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

Google_4 is a small static web project. Its only real content is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs in the browser on a single `<canvas>`.

- `index.html` (~1,670 lines): the entire game. All CSS is in a `<style>` block and all JavaScript is in one inline `<script>` block (starts around line 422). There are no external dependencies, no bundler, and no build step.
- `README.md`: a one-line title. It is not a full project description.

There is no `package.json`, test suite, linter, or CI configuration. Do not invent build or test commands. Verify changes by opening `index.html` in a browser, for example with a simple static server (`python3 -m http.server`) or the Playwright setup described in the environment instructions.

## Repository layout and conventions

- Keep the game self-contained in `index.html`. Do not add frameworks, CDN scripts, or extra build tooling unless the user asks for them.
- Keep the existing code style: `const` for tuning tables (`DIFFICULTIES`, `THEMES`, `ENEMY_TYPES`, `BOSSES`), camelCase functions, and `UPPER_SNAKE_CASE` constants.
- Persistent settings use `localStorage` keys with the `skyfighter.` prefix (`STORAGE_BEST`, `STORAGE_MUTE`, `STORAGE_DIFF`, `STORAGE_REDUCED`). Wrap new storage access in try/catch, because storage can be unavailable in private windows or sandboxed frames.
- The game must remain playable on phones. Keep the touch controls (joystick zone, fire button, bomb button) working alongside keyboard and mouse input, and keep the layout responsive. The page uses `touch-action: none` and `user-select: none` on purpose.

## Game architecture (inside `index.html`)

- **Tuning tables**: `DIFFICULTIES` (easy / normal / hard, controlling spawn rate, enemy shooting, lives, bombs, and boss HP), `KILLS_PER_STAGE` (18), `THEMES` (six stage skies), `ENEMY_TYPES` (grunt, interceptor, tank), and `BOSSES` (six bosses, cycled by stage). Balance changes usually belong here, not in the update loop.
- **Core loop**: `update(dt)` advances the simulation each frame. Drawing functions such as `drawPlane` and `drawBossShip` handle rendering. Game state lives in top-level `let` variables (`score`, `lives`, `bombCount`, `stage`, `chain`, `multiplier`, and others). `resetGame()` restores the starting state.
- **Weapons**: `player.weapon` is either `'vulcan'` or `'laser'`. `fireWeapon()` implements both, and `applyPowerUp()` switches between them. Boss attack patterns are helper functions such as `fireRadial`, `fireAimedSpread`, `fireSpiralBurst`, `fireHomingSeeded`, and `fireDoubleRing`.
- **Performance**: `trackPerf(dt)` sets a `quality` level (0 full, 1 medium, 2 low) from frame timing. New visual effects should respect this level and the `reducedMotion` setting.
- **Audio**: Web Audio is created lazily by `ensureAudio()`, and effects are produced by `beep()` and `noiseBurst()`. Respect the `muted` flag.
- **Accessibility**: `announce()` writes to a live region for screen readers. Keep announcements in sync with important state changes such as stage starts, boss warnings, and game over.

## Controls (for reference when changing input code)

- Move: arrow keys or WASD. Touch: left-side joystick zone.
- Fire: Space (hold). Touch and mouse: fire button, with mouse aiming on the canvas.
- Bomb: X or either Shift key. Touch: bomb button.
- Pause: P or Escape.

Input is wired in the `keydown`/`keyup` listeners near line 769 and the touch and mouse handlers below them.

## Working agreements

- Make small, focused changes. Preserve existing behavior unless the task asks for a change.
- After changing gameplay values, check that the three difficulty settings still make sense relative to each other.
- Do not commit generated files, screenshots, or local tooling output to the repository.
- Git: develop on the branch assigned for the session. Commit messages should be short and imperative, in the style of the existing history (for example, "Add Sky Fighter: ..."). Do not open a pull request unless the user asks for one.
