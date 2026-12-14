# Session Log

---

## 2026-07-08 - Restore project after dead PC, migrate PyQt5 → PyQt6

**Files modified:**
- `run_sudoku_complete.py`, `run_sudoku_solver.py`, `run_generator.py`, `fetch_puzzle.py`,
  `player/sudoku_cell.py`, `player/sudoku_grid.py` - ported from PyQt5 to PyQt6 (working)

**Context:**
- Project restored from a dead PC; code was intact, but the whole app was written against
  PyQt5, while only PyQt6 was installed (per global standard). Chose to migrate rather than
  install PyQt5 alongside.
- Migration: `PyQt5` → `PyQt6` imports, `QAction` moved from `QtWidgets` to `QtGui`,
  `.exec_()` → `.exec()`, and all unscoped enums qualified (e.g. `Qt.AlignCenter` →
  `Qt.AlignmentFlag.AlignCenter`, `Qt.black` → `Qt.GlobalColor.black`, `QFont.Bold` →
  `QFont.Weight.Bold`, etc.) — PyQt6 removed the PyQt5 backward-compat shortcuts for these.
- Left `player/sudoku_player.py`, `fetch_puzzle_backup.py`, `_patch.py`, `_write_helper.py`
  untouched — not imported by any live entry point, so out of scope.

**Status:** User confirmed `run_sudoku_complete.py` works after fixing a `Qt.black` enum
miss in `sudoku_grid.py`. `run_sudoku_solver.py`, `run_generator.py`, `fetch_puzzle.py`
launch without crashing; user was mid-testing these when session ended.

**Next steps:**
- Finish exercising solver/generator/fetch_puzzle dialogs — any interactive code path not
  yet clicked could still have an unqualified PyQt5-style enum lurking.
- No git repo yet in this project — consider `git init` if version history is wanted.

---

## 2026-07-09 - Fix NYT puzzle fetch (cookie popup) and push first commit

**Files modified:**
- `fetch_puzzle.py` - `FAVORITES` list now points at the NYT sudoku chooser page instead of
  direct `/easy`/`/medium`/`/hard` deep links; dropped the abandoned Guardian favorite
  (working)

**Context:**
- User reported the fetcher couldn't find puzzles on NYT — direct difficulty links loaded
  a cookie-consent overlay that blocked `window.gameData` from populating before
  extraction ran, so `Extract Puzzle` failed. Root cause confirmed interactively: dismissing
  the popup let extraction succeed.
- Landing on the general chooser page (`https://www.nytimes.com/puzzles/sudoku`) lets the
  user click through to a difficulty via NYT's normal flow, avoiding the stuck state.
- Also noticed (not a bug): `QWebEngineView` sometimes doesn't repaint the loaded page
  until the pane receives a click — a known Chromium/Qt compositing quirk on Windows, not a
  loading failure. Confirmed via temporary debug prints that the page and extraction both
  succeed even when the pane looks blank; the prints were removed afterward.
- Guardian extraction code (`GUARDIAN_JS`, `extract_guardian`, `detect_site` branch) is now
  unused dead code left in place — not removed this session, out of scope.

**Status:** Working. Committed (`a1106e8`) and pushed to `origin/main`
(`https://github.com/clivexx/sudoku.git`) — first push since the repo was restored.

**Next steps:**
- Finish exercising solver/generator dialogs for lingering PyQt5-style enum issues
  (carried over from last session).
- Consider removing the now-dead Guardian extraction code from `fetch_puzzle.py` if Guardian
  support stays abandoned.

---

## 2026-07-12 - Fix Show Errors checkbox + keyboard-entry crash; stop tracking custom puzzles

**Files modified:**
- `run_sudoku_complete.py` - two bug fixes (working, verified via real GUI events)
- `.gitignore` - added `library/puzzles_custom.json`
- `library/puzzles_custom.json` - removed from git tracking (kept on disk)

**Context:**
- User reported "the show errors switch doesn't work". Root cause: PyQt6's `Qt.CheckState`
  is a plain `Enum`, not `IntEnum` (confirmed interactively: `2 == Qt.CheckState.Checked`
  is `False` under PyQt6 6.11). `toggle_show_errors_checkbox` compared the raw `int` from
  `stateChanged` directly against `Qt.CheckState.Checked`, so the comparison was always
  `False` and `show_errors` never actually flipped on. Fixed by wrapping the int:
  `Qt.CheckState(state) == Qt.CheckState.Checked`.
- While building a GUI-driven verification (QTest simulating real mouse clicks + key
  presses on the running window), discovered a second, more severe bug in the same area:
  `keyPressEvent` called a nonexistent method `self.select_number` for every digit
  key (1-9, Delete/Backspace/0), crashing the entire app with `AttributeError` on any
  keyboard number entry. The correct method (used by the real number-pad buttons) is
  `select_number_button`. Fixed by renaming the two calls.
- Also asked to stop committing `library/puzzles_custom.json` - it's session-generated
  puzzle data (grows as the user plays/imports puzzles), not project source. Removed from
  git tracking with `git rm --cached` and added to `.gitignore`; left untouched on disk.
- Both bugs verified end-to-end by driving the actual running `SudokuPlayerWindow` with
  `QTest.mouseClick`/`QTest.keyClick` (real Qt events through the real widgets), not by
  calling the handler methods directly.

**Status:** Working. Committed (`a54a5ad`) and pushed to `origin/main`.

**Next steps:**
- Finish exercising solver/generator dialogs for lingering PyQt5-style enum issues
  (carried over from prior sessions).
- Worth a broader sweep for other stale/renamed method references or `Qt.CheckState`-style
  enum comparisons left over from the PyQt5→PyQt6 migration, since both bugs found this
  session were migration artifacts hiding in code paths nobody had exercised yet.

---

## 2026-07-17 - Fix Show Errors checkbox desync on new/restarted puzzle

**Files modified:**
- `run_sudoku_complete.py` - one-line fix in `reset_for_new_puzzle()` (working, verified)

**Context:**
- User reported "Show Errors" sometimes stops working, but toggling it off and on fixes it.
- Root cause: `SudokuGame.start_game_from_string()` (`player/sudoku_game.py:69`) always
  resets `self.show_errors = False` when a puzzle starts or restarts, but
  `reset_for_new_puzzle()` never resynced the `show_errors_cb` checkbox widget to match. If
  the box was checked before starting a new puzzle or hitting Restart, it stayed visually
  checked while the underlying `game.show_errors` was actually `False` — so errors silently
  stopped displaying despite the box looking ticked. The first off/on click cycle just
  resynced the mismatched state; the second click was what actually turned it back on,
  which is why "toggle it off and on" looked like a fix.
- Fixed by adding `self.show_errors_cb.setChecked(False)` to `reset_for_new_puzzle()`,
  which is the single entry point both `start_new_game()` and `restart_puzzle()` call.
- Verified with a scripted repro: checked the box, started a new game, confirmed both
  `game.show_errors` and `show_errors_cb.isChecked()` come out `False` together
  post-fix (previously the checkbox stayed `True`).

**Status:** Working, not yet committed.

**Next steps:**
- Finish exercising `run_sudoku_solver.py` / `run_generator.py` dialogs for lingering
  PyQt5-style enum/method issues (carried over from prior sessions).
- Broader sweep for other UI-widget/game-state desyncs of the same shape (checkbox/flag
  reset via `start_game_from_string()` without a matching widget resync) — this is the
  second instance of a widget-vs-state mismatch found in this app's controls.

---

## 2026-12-14 - Windows changes committed on a branch; Fedora merge pending

**Context:**
- Sudoku was modified on Fedora, but nothing was pushed to GitHub and no BRIDGE stick was
  attached, so the Fedora changes couldn't be seen from Windows.
- Windows' own uncommitted work (07-17 Show Errors resync fix, 07-12/07-17 notes, six puzzles
  solved) committed on branch `windows-changes` (`1b3687d`, `a6578ac`, `1fd410e`); `main`
  left equal to `origin/main` (`a54a5ad`). Nothing pushed.

**Next steps:**
- ~~Push from Fedora; then here: `git switch main`, `git pull`, merge `windows-changes`
  (conflicts likely in CLAUDE.md / SESSION_LOG.md, maybe `run_sudoku_complete.py`), push.~~
  Superseded by the correction below - a Fedora push of this repo would bring nothing.

---

## 2026-12-14 - Correction: where the Fedora changes actually are

**Context:**
- The Fedora changes were never made in this repo. Fedora ported Sudoku as cycle
  `05-sudoku-port` of its `sway-shell` project: code in GitHub `clivexx/sway-shell`
  (`05-sudoku-port/`, fully pushed); its puzzle library (git-ignored there) copied to Drive
  `Transfers\fedora-dev-data\desktop\sway-shell\05-sudoku-port\library\` on 2026-12-12.
  Found via `Devices_msgs\projects\fedora-retirement` (activity-manager project session).
- **Code changes on Fedora** (vs this repo):
  - Remaining count on number buttons as asterisks, up to 5 per row (2026-11-30) - portable.
  - Fetcher closes itself 3 s after handing the puzzle to the player (2026-09-30) - portable.
  - Layout: grid far left, number/note buttons next, info panel last (2026-11-11/11-30) - made
    for a damaged laptop-screen patch; optional now the T14 is docked (Clive to decide).
  - Difficulty dialog opened after the main window is shown (2026-10-02) - Sway fix, harmless.
  - Not to port: `Adwaita Sans` font, Wayland `setDesktopFileName` app_id lines.
- **Library differences** (Fedora copy vs `windows-changes` HEAD):
  - `puzzles_custom.json`: 52 NYT puzzles only on Fedora (2026-09-30 .. 12-10), 8 only here
    (09-22 .. 10-11, 12-14); no puzzle differs where both have it - a straight union.
  - Built-ins marked solved only on Fedora: 1 easy (`900100620...`, 2026-09-30), 2 expert
    (`010320400...`, `000000000920403...`, both 2026-11-30). No overlap with the six in
    `1fd410e` (Fedora already had those five expert solves from the 09-19 copy).

**Next steps:**
- `git switch main`, merge `windows-changes` (no remote changes to pull), then on `main`:
  1. merge the library from the Drive copy (union of custom puzzles + the 3 solved marks);
  2. port the asterisk counts and the fetcher auto-close from `sway-shell/05-sudoku-port`;
  3. try the grid-left layout, keep only if Clive likes it.
- Push when done. Currently checked out: `windows-changes`.

---

## 2026-12-14 - Three Fedora changes ported (on `main`, uncommitted)

**Files modified:**
- `run_sudoku_complete.py` - remaining count as asterisks (5 per row); grid far left, number/note
  buttons next, info panel last - working (headless check: `9\n*****\n****`, order grid/right/left)
- `fetch_puzzle.py` - closes itself 3 s after "Save & Play" hands over to the player - compiles;
  not run (needs the NYT page)

**Context:**
- Clive chose three of the four Fedora code changes; the fourth (difficulty dialog after the main
  window) was a Sway fix and is not ported. Font and Wayland app_id lines not ported.
- `main` fast-forwarded to `windows-changes` (`1fd410e`) first; nothing pushed.

**Next steps:**
- Clive: look at the player and a real NYT fetch -> Save & Play.
- Library merged from the Drive copy (2026-12-14): 52 Fedora-only NYT puzzles appended to
  `puzzles_custom.json` (147 -> 199; git-ignored, pre-merge copy in
  `puzzles_custom.json.bak-2026-12-14`, same size as the original 39,480 bytes); solved marks
  taken from Fedora for 1 easy and 2 expert built-ins.
- Commit and push when agreed.
