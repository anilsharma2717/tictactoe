# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A single-file, browser-based Tic Tac Toe game. No build tooling, package manager, or dependencies — everything (HTML, CSS, JS) lives in `index.html`.

## Running

Open `index.html` directly in a browser (e.g. `start index.html` on Windows). There is no dev server, build step, lint, or test suite.

## Architecture

All logic lives in the inline `<script>` in `index.html`:

- `board` is a flat 9-element array (indices 0-8, row-major) representing the 3x3 grid; `WIN_LINES` enumerates the 8 index triples that count as a win.
- `buildBoard()` creates the 9 cell `<button>` elements once and wires their click handlers; `render()` re-syncs every cell's text/class/disabled state from `board` on each move — there is no virtual-DOM diffing, just a full re-render of 9 cells.
- `handleMove()` is the single state-transition point: writes to `board`, checks for a win via `checkWin()`, checks for a draw, then flips `current` between `'X'` and `'O'`.
- Game-over state (`gameOver`) and the scoreboard (`scores`) are separate from `board`/`current` so "New Round" (`newRound()`) can reset the board without touching cumulative scores, while "Reset Scores" resets both.
- Two-player only (no AI) — both X and O are played on the same device by clicking cells in turn.

## Git workflow

Local commits use clean, descriptive messages and are pushed to `origin/master` on GitHub (`anilsharma2717/tictactoe`) as part of normal work — not just on explicit request. Avoid force-push or history rewrites without explicit confirmation.
