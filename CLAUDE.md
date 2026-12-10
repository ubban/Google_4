# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a single-page browser game, **Sky Fighter** — a Raiden-style vertical shoot-'em-up. The entire game lives in one file, `index.html` (~1,670 lines): inline CSS in `<style>`, inline JavaScript in a single `<script>` block starting around line 422. `README.md` is a placeholder with only the title.

There is no build step, no package manager (`package.json` does not exist), no bundler, no framework, and no test suite. External resources: none — the favicon is an inline SVG data URI.

## Running and testing

- **Run:** open `index.html` directly in a browser. No server is required.
- **Tests:** none exist. Verify changes by playing the game in a browser (keyboard, and touch/mouse emulation for the mobile controls) and checking the console for errors.
- **Lint/build:** none configured. Don't add tooling unless asked.

## Code layout inside `index.html`

Roughly in file order:

- **Config constants** (~line 463–516): `STORAGE_*` localStorage keys, `DIFFICULTIES` (easy/normal/hard tuning for spawn rate, enemy speed, shoot chance, lives, bombs, boss HP), `KILLS_PER_STAGE` (18), `THEMES`, `ENEMY_TYPES` (grunt, interceptor, tank), `BOSSES`.
- **Persistent settings:** best score, mute, difficulty, and reduced-motion are stored in `localStorage` under `skyfighter.*` keys. Keep reads/writes guarded so the game still runs if storage is unavailable.
- **Audio** (~line 543–680): lazily created `AudioContext` (`ensureAudio`), with `beep` and `noiseBurst` helpers. Audio starts only after a user gesture.
- **Input** (~line 769–862): keyboard (`keys[e.code]`), a virtual joystick and fire/bomb buttons for touch, and mouse-follow on the canvas.
- **Game state and loop** (~line 865–1150): `resetGame`, spawning, scoring/chain/multiplier, bombs, weapon firing.
- **Power-ups and bosses** (~line 1304–1505): `applyPowerUp`, boss bullet patterns (`BOSS_PATTERNS`), `updateBoss`, `killBoss`, `loseLife`, `endGame`, `togglePause`.
- **Rendering** (~line 1507–1640): `draw()` and helpers for planes, boss ships, clouds.
- **Main loop:** `loop(now)` at the end, using `requestAnimationFrame`. `trackPerf` adjusts a `quality` level (full / medium / low) when frames run slow.

### Controls (for manual testing)

- Move: arrow keys or WASD. Fire: Space (or the on-screen button on touch). Bomb: X or Shift. Pause: P or Escape.
- Weapons: a weapon power-up raises the weapon level (1 → 3); the next pickup past level 3 toggles vulcan ↔ laser.
- Mouse: the ship follows the cursor over the canvas; holding the mouse button fires.
- Touch: left-side joystick zone to move, on-screen fire and bomb buttons.

## Conventions

- **Keep it a single file** unless the user asks for a split. Don't introduce modules, a build step, or dependencies without a request.
- **Plain JavaScript (ES2017+ style as already used)**, no transpilation. Match the existing style: 2-space indent, `const`/`let`, arrow functions for handlers, descriptive `camelCase` names, `UPPER_SNAKE_CASE` for config constants.
- **Tuning values live in the constants block** (`DIFFICULTIES`, `ENEMY_TYPES`, `BOSSES`, `BOSS_PATTERNS`). Prefer changing those over hard-coding numbers in logic.
- **Mobile-first layout:** the viewport is non-scalable and the canvas is sized through `resize()` against `BASE_W` × `BASE_H` (480 × 720). Check any UI change at phone width.
- **Accessibility hooks:** the `srLive` live region is used for announcements via `announce()`. The reduced-motion setting (defaults to the OS `prefers-reduced-motion` preference) tones down screen shake and flashes. New shake or flash effects should respect `reducedMotion`.
- Don't remove the `touch-action`/`user-select` rules on `html, body` — they keep touch gestures from scrolling or selecting text during play.

## Git

- Development branch for this session: `claude/gifted-tesla-lxd7vj`. Push there with `git push -u origin <branch>`; don't push to other branches without permission.
- Commit history is short (two commits). Use concise, imperative commit subjects, e.g. `Add Sky Fighter: ...`.
- Don't commit secrets or local config (`.env`, `.claude/settings.local.json`).

## Notes for future changes

- If you add a file that is not `index.html`, a `package.json`, or a test setup, update this file's "Running and testing" and "Code layout" sections so they stay accurate.
- Keep `README.md` as the user's document; don't rewrite it unless asked. It currently only contains the title.
