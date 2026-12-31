# `bvein` (`bv`) — Architecture & CLI Specification

## 1. Overview
`bvein` (installed binary: `bv`) is a cross-platform CLI utility written in **Blood** that unifies and modernizes `ls`, `cat`, and `touch` into a single fast, ergonomic tool.

- **Targets**: Linux, macOS, Windows
- **Core Philosophy**: Zero-friction defaults (`bv <path>` infers intent) paired with explicit subcommands (`list`, `read`, `touch`) and clean algebraic-effect boundaries.

---

## 2. Project Structure
```text
bvein/
├── Blood.toml              # Package manifest (verify exact filename/schema with local toolchain)
├── ARCHITECTURE.md         # System design & CLI specification
├── README.md               # User guide & installation
├── src/
│   ├── main.blood          # Entry point, top-level effect handlers, exit code mapping
│   ├── cli.blood           # Argument parser & smart-default path resolution
│   ├── effects.blood       # Algebraic effects (FileSystem, Terminal, Clock, Error)
│   ├── platform.blood      # OS-specific abstractions (paths, permissions, ANSI/TTY)
│   └── commands/
│       ├── mod.blood       # Command dispatcher
│       ├── list.blood      # `ls` implementation (standard, long, tree views)
│       ├── read.blood      # `cat` implementation (line numbers, head/tail, binary guard)
│       └── touch.blood     # `touch` implementation (create, timestamp update, `-p` parents)
└── tests/
    └── integration.blood   # End-to-end tests using mock/temp filesystem handlers
```

---

## 3. Algebraic Effects Design (`src/effects.blood`)
Separate pure command logic from OS side effects so commands are deterministic and testable:

- **`FileSystem` effect**: `read_dir`, `read_file`, `write_file`, `create_dir_all`, `metadata`, `set_times`, `exists`, `is_dir`.
- **`Terminal` effect**: `print`, `eprint`, `is_tty`, `supports_color`.
- **`CliError` effect**: Structured errors (`NotFound`, `PermissionDenied`, `IsDirectory`, `BinaryFileWarning`, `InvalidArgs`) caught in `main.blood` to print clean messages and return non-zero exit codes.

---

## 4. CLI Specification

### Smart Default Dispatch (`bv [path]`)
When no subcommand is given:
- `bv` (no args) $\rightarrow$ runs `bv list .`
- `bv <dir>` $\rightarrow$ runs `bv list <dir>`
- `bv <file>` $\rightarrow$ runs `bv read <file>`
- `bv <nonexistent_path>` $\rightarrow$ returns `NotFound` error with a hint to use `bv touch <path>`

### Subcommands & Flags

#### 1. `bv list [path]` (alias: `ls`)
Lists directory contents sorted with directories first, then alphabetically.
- `-a, --all`: Include hidden files/directories (starting with `.` or OS hidden attribute).
- `-l, --long`: Detailed table view (permissions/attributes, human-readable size, modified date, name).
- `-t, --tree`: Recursive tree view.
- `-d, --depth <n>`: Max recursion depth when using `--tree`.
- `--no-color`: Force disable ANSI styling.

#### 2. `bv read <file...>` (alias: `cat`)
Reads and prints one or more files to stdout.
- `-n, --number`: Prefix output lines with right-aligned line numbers.
- `-h, --head <n>`: Print only the first `n` lines.
- `-t, --tail <n>`: Print only the last `n` lines.
- `-f, --force`: Print binary files without warning.
- `--no-color`: Force disable ANSI styling.

#### 3. `bv touch <file...>` (alias: `new`, `mk`)
Creates empty files if missing, or updates modification/access timestamps if they exist.
- `-p, --parents`: Recursively create missing parent directories before creating the file.
- `-c, --no-create`: Only update timestamps on existing files; do not create new ones.

#### Global Flags
- `--help`: Print usage summary.
- `--version`: Print version string.

---

## 5. Cross-Platform Rules (`src/platform.blood`)
- **Paths**: Use standard path joining/normalization (`/` vs `\`) rather than string concatenation.
- **Colors/TTY**: Auto-disable ANSI escape codes if stdout is redirected/piped or `--no-color` is passed.
- **Metadata**: Format Unix mode bits (`rwxr-xr-x`) on POSIX and standard file attributes (`readonly`, `dir`, `archive`) on Windows gracefully.

