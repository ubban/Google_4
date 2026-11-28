# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`Google_4` is a small, dependency-free static web project. Its only game is **Sky Fighter**, a Raiden-style vertical shoot-'em-up that runs entirely in the browser.

Files:

- `index.html` — the whole game: inline `<style>`, markup, and one inline `<script>` (~1,670 lines). There is no build step, bundler, package manager, or test suite.
- `README.md` — a one-line title. Keep it minimal unless the user asks otherwise.

Git: the default development branch for this session is `claude/gifted-tesla-gjqp1w`. Do not push to other branches without explicit permission.

## Running the project

No build is needed. Open `index.html` directly in a browser, or serve the directory with any static server, for example:

```
python3 -m http.server 8000
```

Then visit `http://localhost:8000/index.html`.

## Architecture of `index.html`

- **Single file.** Keep CSS, markup, and JS in `index.html` unless the user asks for a split. Do not add npm dependencies or a bundler without being asked.
- **Canvas rendering** with a `requestAnimationFrame` loop (`loop(now)` → `update(dt)` → `draw()`). Game state lives in top-level `let`/`const` variables inside the script.
- **Config tables** near the top of the script drive balance. Prefer editing these over hard-coding numbers in logic:
  - `DIFFICULTIES` — `easy` / `normal` / `hard` spawn rates, enemy speed, enemy shot chance, starting `lives`, starting `bombs`, and `bossHpMul`.
  - `THEMES` — the six stage background palettes; a stage cycles through them.
  - `ENEMY_TYPES` — `grunt`, `interceptor`, `tank` (size, hp, speed multiplier, score, and the `minStage` they first appear in).
  - `BOSSES` — six bosses (VANGUARD → TITAN) with colors and `hpMul`.
  - `BOSS_PATTERNS` and the `fire*` helpers (`fireRadial`, `fireAimedSpread`, `fireColumns`, `fireSpiralBurst`, `fireCross`, `fireHomingSeeded`, `fireDoubleRing`) define boss attack patterns.
  - `KILLS_PER_STAGE` (18) controls stage progression.
- **Adaptive quality.** `trackPerf` watches frame times over 45 frames and steps `quality` between 0 (full), 1 (medium), and 2 (low). Respect this when adding expensive effects.
- **Audio** is synthesized with the Web Audio API (`beep`, `noiseBurst`, `panFor`). It is created lazily by `ensureAudio()` after a user gesture.
- **Persistence** uses `localStorage` under the keys `skyfighter.bestScore`, `skyfighter.muted`, `skyfighter.difficulty`, and `skyfighter.reducedMotion`. Wrap storage access so the game still works when storage is unavailable (private mode, blocked site data).
- **Accessibility.** There is a `prefers-reduced-motion` setting (`reducedMotion`), an `aria-live` region (`srLive`, via `announce()`), and a `reducedMotionPreferred` media-query check. Keep new visual effects compatible with reduced motion.

## Controls (for reference when changing input code)

- Move: arrow keys or WASD. On touch, a virtual joystick on the left.
- Fire: hold Space, or the fire button. Mouse down on the canvas also fires.
- Smart bomb: `X` or either Shift key, or the bomb button.
- Pause: `P` or `Escape`.
- Mute and motion toggles are in the HUD.

Space is `preventDefault`-ed on keydown so the page does not scroll.

## Conventions

- Match the existing style in `index.html`: 2-space indentation, single quotes in JS, `const` by default, `let` when reassigned, and short section comments such as `// ---------- Section ----------`.
- Keep the page responsive. It uses `touch-action: none`, `user-select: none`, safe-area insets, and `clamp()` font sizes. Check that changes still work at phone width and in both mouse and touch play.
- Do not introduce external network requests, CDN scripts, or third-party assets. The game is self-contained.
- Do not add a `package.json`, lint config, or test framework unless the user asks. If you need to verify behavior, load the page in a headless browser (for example, Playwright with the pre-installed Chromium) and check the console for errors.

## Making changes

- Read the relevant section of `index.html` before editing. The file is large, so search with `Grep` for the function or constant you need.
- For balance changes, edit the config tables rather than scattered literals.
- After any gameplay or rendering change, load the page and confirm there are no console errors and that the affected feature works.
- Commit on the development branch with a clear message describing the gameplay or code change.
- Do not create a pull request unless the user explicitly asks for one.
