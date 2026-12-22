# Changes for Asciiverse

This file was started with the Windows build (v1.4.1-av.2); earlier
packaging changes are in the git history and the release workflow.

## Windows (x64 and ARM64, since v1.4.1-av.2)

Built in MSYS2 with clang (UCRT64 for x64, CLANGARM64 for ARM64) against
PDCurses 3.9 in the Windows console, linked statically, as `solitty.exe`
in `solitty-<target>.zip` (`.github/workflows/release.yml`).

- `src/common.c`: `tty_solitaire_generic_error()`'s parameter was named
  `errno`, which Windows' C library defines as a macro; it is `err` now
  (on every platform; nothing else changes).
- `src/solitty.c`: on Windows the termination handlers are set with
  `signal()` for SIGINT and SIGTERM (no `sigaction()`, SIGHUP or SIGQUIT
  there), and `set_escdelay()` is left out under PDCurses, which gets Esc
  as a key of its own.
- Build flags: `PDC_NCMOUSE` gives ncurses' `getmouse(MEVENT *)`;
  `asciiverse/win/ncurses.h` stands in for `<ncurses.h>`;
  `asciiverse/win-pdcurses.sh` builds PDCurses, pinned by its commit.

## macOS

Both architectures are built on the Intel runner (`-arch`), since the
arm64 runners were often not available.
