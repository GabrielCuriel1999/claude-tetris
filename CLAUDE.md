# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

Vanilla HTML/CSS/JS with no dependencies, `package.json`, build step, linter or test suite. Changes are verified by playing the game in a browser.

```bash
start index.html              # open directly (Windows)
python -m http.server 8000    # or serve it at http://localhost:8000
node --check game.js          # syntax check only, if Node is installed
```

## Architecture

`index.html` provides the DOM, `style.css` the look, and `game.js` all the logic. `game.js` is loaded as a classic script (not a module) and keeps its state in top-level `let` variables that every function reads and mutates directly. It calls `init()` on load, and the restart button calls it again, so any new state must be reset there.

- **Cell values are color indices.** `board` cells and the nonzero entries of each shape in `PIECES` hold 1–7, which index into `COLORS`. `PIECES`, `COLORS` and the range in `randomPiece()` (hardcoded `7`) must change together.
- **All movement is validated by `collide(shape, x, y)`** before `current` is changed: moves, rotation wall kicks, gravity, ghost projection and game-over detection.
- **Lock chain:** `lockPiece()` → `merge()` → `clearLines()` → `spawn()` → possibly `endGame()`. It is reached from gravity in `loop()` and from soft or hard drop in the `keydown` handler.
- **HUD updates are explicit.** Code that changes `score`, `lines` or `level` outside the `keydown` handler must call `updateHUD()`.
- **One overlay serves both pause and game over**, toggled with the `hidden` class.

## Gotchas

- `endGame()` calls `cancelAnimationFrame`, but when it is reached from inside `loop()`, the loop still schedules the next frame afterwards, so the game keeps running behind the overlay.
- `togglePause()` does not add `hidden` back to the overlay on resume, so the pause screen stays visible while the game runs.
- The board canvas size in `index.html` must equal `COLS × BLOCK` by `ROWS × BLOCK`. The preview canvas assumes a 4×4 grid of 30px cells (`drawNext()`).

## Conventions

The README, `<html lang>` and overlay messages are in Spanish; the side panel labels (SCORE, LINES, LEVEL, NEXT, CONTROLS) are in English. The README documents controls, scoring and tunable constants, so update it when those change.
