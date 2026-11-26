# Dot Explorer

A terminal file manager written in C with `ncurses`. It features a dual-pane side-by-side interface for directory browsing and file operations.

> The project is currently under active development. Please back up important files before performing delete, move, or copy operations.

## Features

- Directory navigation and history tracking per pane.
- Incremental filtering by name.
- Multi-selection, copy, cut, paste, rename, create, and delete.
- Sorting by name, size, and date.
- Background single-file copy with cancellation via `Esc`.

## Keybindings

| Key | Action |
| --- | --- |
| `Tab` | Switch active pane |
| `k` / `↑` | Move selection up |
| `j` / `↓` | Move selection down |
| `Enter` / `→` | Open selected directory or file |
| `h` / `←` / `Backspace` | Go to parent directory |
| `Ctrl+O` | Go back in active pane history |
| `Ctrl+]` | Go forward in active pane history |
| `r` | Refresh directory |
| `/` | Filter entries by name |
| `Space` | Toggle selection for current entry |
| `c` / `x` / `p` | Copy / cut / paste |
| `d` / `R` | Delete / rename entry |
| `n` / `N` | Create file / directory |
| `s` / `S` / `D` | Sort by name / size / date |
| `i` | Show file properties |
| `q` | Quit |
| `Esc` | Cancel an ongoing copy operation |

The active pane is visually highlighted. Copy, cut, and paste operations operate on the selection and directory of the active pane.

## Requirements and Building

Requirements: GCC or Clang, CMake, `ncursesw`, and pthread support.

On Debian or Ubuntu:

```sh
sudo apt-get install build-essential libncurses-dev
cmake --build build
./dot-explorer
```

On Windows, use the **MSYS2 MinGW-w64** environment with GCC, CMake, ncurses, and pthreads installed. Open the MinGW-w64 terminal, run `cmake --build build`, and run the resulting executable. The CI workflow in this repository tests Linux with GCC and Clang; Windows is not currently covered by CI.

## Header Organization

Implementation headers and contracts between modules reside in `src/` and are internal to the application. `include/` is reserved for a future public API intended for external consumers; the project does not currently expose such an API.
