# Project: Sudoku

**Updated:** 2026-12-17
**Status:** Working (Prod - maintenance only)

## What This Is
Interactive Sudoku player with hints and puzzle library

## Tech Stack
- Python 3 + PyQt6
- Entry points: `run_sudoku_complete.py` (main player), `run_sudoku_solver.py` (technique
  research tool), `run_generator.py` (puzzle generator), `fetch_puzzle.py` (web puzzle
  importer, needs PyQt6-WebEngine)
- Shared logic in `shared/` (solver, analyzer, library — no Qt dependency), shared widgets
  in `player/` (grid, cell)

## Current State
- Restored from a dead PC; migrated from PyQt5 to PyQt6 since only PyQt6 was installed.
- `run_sudoku_complete.py` confirmed working by user, including "Show Errors" checkbox and
  keyboard digit entry (both fixed 2026-07-12 — see Notes). A follow-up "Show Errors"
  desync (checkbox stayed checked while errors were actually off after starting/restarting
  a puzzle) was fixed 2026-07-17 — see Notes.
- `fetch_puzzle.py` NYT extraction confirmed working; favorite now points at the puzzle
  chooser page (`/puzzles/sudoku`) rather than direct difficulty links, which avoids a
  cookie-consent overlay that blocked `window.gameData` from loading. Dead Guardian
  extraction code removed.
- `run_sudoku_solver.py`, `run_generator.py` launch without crashing; full interactive
  testing still in progress.
- `player/sudoku_player.py`, `fetch_puzzle_backup.py`, `_patch.py`, `_write_helper.py` are
  unused/backup files, still on PyQt5, not part of the live app.
- Git repo initialized and pushed to `origin/main`
  (`https://github.com/clivexx/sudoku.git`).
- `library/puzzles_custom.json` is no longer tracked in git (session-generated puzzle
  data) — stays local only, listed in `.gitignore`.

## Next Steps
1. Finish testing solver/generator interactive paths for stray PyQt5-style unscoped enums
   or stale method references — two such bugs (checkbox enum comparison, keyboard entry
   crash) were just found lurking in `run_sudoku_complete.py`, so other unexercised paths
   are suspect too.
2. Broader sweep for other UI-widget/game-state desyncs of the same shape as the
   Show Errors checkbox bug (a game-state flag reset in `SudokuGame` without a matching
   widget resync in the UI layer) — see Notes.

## Setup
```
pip install PyQt6 PyQt6-WebEngine
python run_sudoku_complete.py
```

## Notes
- Migrated 2026-12-17 from `C:\dev\Sudoku` (kept there as archive). Home icons: "Sudoku" and
  "Sudoku fetch".
- Solved marks and other changes in `library/` stay local: do not commit them unless asked (Clive).
- This app is PyQt6, not PyQt5. All enum access must be fully qualified
  (`Qt.AlignmentFlag.AlignCenter`, `Qt.GlobalColor.black`, `QFont.Weight.Bold`, etc.) —
  PyQt6 dropped the unscoped shortcuts PyQt5 allowed via sip. If you hit
  `AttributeError: type object 'X' has no attribute 'Y'` on a Qt class, that's almost
  certainly the cause.
- PyQt6's `Qt.CheckState` is a plain `Enum`, not `IntEnum` — comparing the raw `int` from a
  `stateChanged` signal directly against `Qt.CheckState.Checked` is always `False`. Wrap it:
  `Qt.CheckState(state) == Qt.CheckState.Checked`. This bit the "Show Errors" checkbox; check
  for the same pattern if another checkbox/tri-state control seems inert.
- `SudokuGame.start_game_from_string()` resets `show_errors = False` internally on every new
  puzzle/restart, but no code resynced the `show_errors_cb` widget to match — so the
  checkbox could stay visually checked while errors were actually off. Fixed by adding
  `self.show_errors_cb.setChecked(False)` to `reset_for_new_puzzle()` (the single entry
  point both `start_new_game()` and `restart_puzzle()` call). If another control seems to
  "need toggling twice" to take effect, suspect the same pattern: a game-state reset with no
  matching widget resync.
- `QWebEngineView` in `fetch_puzzle.py` sometimes doesn't repaint a loaded page until the
  pane is clicked — a Chromium/Qt compositing quirk on Windows, not a functional bug. If a
  page looks blank, click into it before assuming the load failed.
