# CXLXViewer

Viewer for LX (Linear Executable) files: 32-bit OS/2 programs and DLLs. Read-only; the file is never changed.

| Program | Use |
|---|---|
| `cxlxviewer` | console |
| `cxlxviewer-tui` | terminal window |
| `cxlxviewer-gui` | desktop window |

## What it shows

- DOS header and stub, linear header.
- Objects and the object page map; packed pages (EXEPACK1/2) are also shown expanded.
- Entry table, names, imports, fixup pages and fixups.
- Resources, module directives, debug data, overlay.

Every file also gets the common pages: memory map, imports, exports, resources,
symbols, strings, entropy, hashes, hex, disassembly and structures.
A file of another format opens with the common pages only.

## Console

```
cxlxviewer --info program.exe
cxlxviewer --list program.exe
cxlxviewer --show "Linear header (LX)" program.exe
cxlxviewer --disasm entry program.exe
cxlxviewer --extract "Linear header (LX)" -o out.bin program.exe
```

Pages print as Markdown tables: a `### PATH (view; offset; size)` heading, a
header row, a `|---|---:|` row (numbers right-aligned), one row per item
(`|` in a cell is `\|`) and a `Rows: N` line. Structure pages have the
DataStructs Comment column (flags, enum names, sizes, timestamps); text pages
print in a fenced block, hex pages as an Offset/Hex/Text table (first 4 KiB;
the rest with `--hex`), disassembly as an Address/Offset/Bytes/Instruction
table. `--all` prints every page in `--list` order. Tables longer than 2000
rows end with `... N more rows (use --show PATH --all-rows)`; `--all-rows`
prints them in full. `--plain` gives the older space-aligned columns.

Add `--json` for JSON output (unchanged; `--all --json` prints one `--show`
JSON object per line). `--help` lists all options.

Exit codes: 0 ok, 1 not a LX file, 2 wrong options, 3 read or page error.

## Windows

Page tree on the left, selected page on the right. Open a file with Ctrl+O,
by drag and drop, or on the command line.

| Key | Action |
|---|---|
| Ctrl+O / Ctrl+R | open / recent files |
| F5 | reload |
| Ctrl+F, F3 | find |
| Ctrl+H / Ctrl+D | hex / disassembly of the selected row |
| Ctrl+S | save the selected bytes |
| Ctrl+Q | quit |

## Build

For a Git checkout, run `git submodule update --init` before configuring.

Needs CMake 3.21+ and the sibling `_mylibs` folders.

```
cmake --preset windows-msvc-x64
cmake --build --preset windows-msvc-x64
ctest --preset windows-msvc-x64
```

Or use `build.bat test` (MSVC) or `build_mingw.bat test` (MinGW) in
`F:\ownCloud_build\CXLXViewer`.

## Tests

The tests in `private_tests` use real LX files from `F:/out_iso/out_tmp2/LX`. They check the pages against an
independent reader, run every console option, open damaged copies, and walk
every page in the GUI and TUI. `private_tests/tables.py` checks every page of `--all` (table
shape, `Rows: N`, cells) against `--all --json` and `--list --json`.

License: MIT.
