# Kitty graphics in Windows Terminal: fork status

Public fork 312-dev/terminal-kitty-graphics (transferred from GraysonCAdams/terminal on
2026-10-30), branch `kitty-graphics` from tag v1.26.2734.0 (Preview). Its front page is
`.github/README.md`, which GitHub shows ahead of upstream's root README. GitHub Actions are off on
the fork so upstream's CI never runs here.
Goal: Claude Code's inline images, i.e. the kitty graphics subset it uses, nothing more.
Never PR upstream (AGENTS.md bans AI-authored contributions).

## Scope (what Claude Code sends)

- APC `ESC _ G <keys> ; <base64> ESC \`, chunked with `m=1`.
- `a=q` probe (answer `OK`), `a=t`/`a=T`/`a=p` with `U=1` (virtual placement), `a=d` delete.
- `f=100` PNG (WIC decode), `f=32`/`f=24` raw. `t=d` (data in the command) and `t=f` (a file, see
  "Files" below); `t=t/s` answered with an error so clients fall back. `o=z` unsupported (error).
- Unicode placeholders: U+10EEEE, image id in the foreground colour (24-bit or 256), row and
  column in diacritics (kitty's rowcolumn-diacritics table), inherited from the left cell when
  omitted.
- Direct placement (no `U`): painted at the cursor, cursor moved past it.

## Design

- Parser: `StateMachine` collects APC text (it ignored it before) and hands it to the engine on
  ESC; `OutputStateMachineEngine` -> `ITermDispatch::KittyGraphicsCommand`.
- `AdaptDispatch` owns a `KittyGraphics` (src/terminal/adapter). Inside ConPTY it does nothing:
  conhost forwards the raw APC to the terminal and must not answer.
- Placeholders: `PrintString` splits text at U+10EEEE, writes a space per placeholder, then paints
  that cell's tile into the row's `ImageSlice` (cells 40 virtual px tall, as wide as the font's
  cell shape gives, so pictures keep their aspect ratio; the renderer scales).
  Text written over a cell already erases its image pixels, so TUI redraws stay correct.
  ConPTY cuts output anywhere, so a placeholder's marks can start the next `PrintString`; a
  placeholder ending its text short of three marks stays open, and leading marks of the next text
  (cursor unmoved) are read into it and the cell repainted. Without this they drew as coloured specks.

- Files (`t=f`): the payload is a path. A program in WSL names a file on a Windows drive by its
  mount point, so `/mnt/c/x` is read as `C:\x`; a Linux-only path has no Windows path and is
  refused, as is anything that is not a drive path (a UNC path would make the terminal sign in to a
  server a printed escape sequence names). Only files under the user's temp folder (`GetTempPathW`)
  are read, so printing to the terminal cannot make it open any file the user can.
- Video: a client plays a clip by sending each frame as a new image under the same id, and prints
  the placeholders once. `_placed` notes where each image's cells were painted (by the row's index
  in the buffer's storage, which survives scrolling), and a transmission under a known id repaints
  those cells if they still hold the placeholder's space in the image's colour.
- A boxed image sent at about the box's pixel size (it fits, and fills it to within 5%) is copied
  into a canvas of real font cells, unscaled. Otherwise it is resampled into the 40 px virtual
  cells. Resampling a 1200 px frame took longer than a 60 fps frame lasts.

## State

- [x] VS Community 2026 installed from the tag's .vsconfig
- [x] Developer Mode on (needed to register the dev package)
- [x] Kitty code written (KittyGraphics.cpp/.hpp, parser APC collection, PrintString hook)
- [x] Build with kitty code, install as "Terminal Dev" (2026-10-30)
- [x] Test script (plain + placeholder) draws
- [x] Claude Code + show-your-work draws (force flag in profile env)
- [ ] Terminal Dev as the default terminal, sessions moved over
- [x] Scheduled rebase-and-rebuild on new Preview tags (kitty/update.ps1, task "WT Kitty Update", Sundays 3 AM)
- [x] Touch as mouse input: tap clicks, swipe scrolls (wheel events to mouse-reading programs), hold
  0.4 s then drag selects. Tested on the touch screen 2026-10-31. Speed: one wheel notch per row of
  finger travel (`TermControl.cpp`).
- [x] kitty/restart.ps1: closes Terminal Dev, installs the pending build, reopens given dtach
  sessions as tabs. Start it detached; run inline it dies with the window it closes. Each tab
  runs `claude-attach <session>` from the dotfiles repo, which also repoints the session's
  `$WSL_INTEROP` at the new tab. Start restart.ps1 from a shell whose own `$WSL_INTEROP` is alive
  (or through WMI or a scheduled task): from a dead one it runs in session 0 and `wtd.exe` fails
  with "Access is denied".

## Building and updating

kitty/update.ps1, run weekly by the scheduled task "WT Kitty Update" under C:\src\tools\pwsh
(portable PowerShell 7.6.9): rebases onto the newest Preview release, builds, pushes, installs, and
toasts. `-Force` rebuilds without a new release; `-NoRebase` rebuilds on the current base (for a
fix while the newest release's rebase conflicts). A loose package registration cannot be deferred
(`-DeferRegistrationWhenPackagesAreInUse` is not in the `-Register` parameter set), so while Terminal
Dev runs the build is left pending in C:\src\wt-dev\PENDING and the task "WT Kitty Install" runs
`update.ps1 -InstallPending` every 30 minutes until Terminal Dev is closed.
Both tasks start pwsh through `conhost.exe --headless`: the default terminal is delegated to
Windows Terminal, so a bare pwsh (even with `-WindowStyle Hidden`) flashes a tab and minimizes the
window on every run.
The rebase runs under Windows git, which has no global identity here: the repo's local config
sets user.name and user.email, or every rebase fails and update.ps1 reports it as a conflict.
Not from WSL: WSL passes both PATH and Path, and MSBuild dies on the duplicate
(MSB6001). Not under the Store pwsh: build steps it starts cannot find pwsh.exe. Each build is
unpacked to C:\src\wt-dev\<tag>-<time> (three kept) and registered from there (Developer Mode). The
first build was registered from C:\src\wt-dev-loose by hand.

## Settings

Terminal Dev keeps its own settings (Packages\WindowsTerminalDev_8wekyb3d8bbwe\LocalState). They are
the Preview settings plus `profiles.defaults.environment.CLAUDE_CODE_FORCE_TERMINAL_IMAGES = "1"`.
WT itself adds profile environment names to WSLENV; setting WSLENV there drops WT_SESSION.
