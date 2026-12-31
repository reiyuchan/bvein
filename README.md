# bvein (`bv`)

`bvein` is a small, fast, cross-platform CLI written in [Blood](https://bloodlang.dev)
that unifies and modernizes `ls`, `cat`, and `touch` behind one zero-friction command.

- **Smart defaults**: `bv <path>` figures out whether to list or read.
- **Explicit commands**: `list`, `read`, and `touch` with short aliases.
- **Testable design**: filesystem, terminal, and clock access go through Blood
  algebraic-effect services, so commands can run against the real host or an
  in-memory mock.
- **Cross-platform**: path handling comes from `std.path`; colors disable
  automatically when stdout is not a TTY; permissions adapt to POSIX modes or
  Windows attributes.

## Installation

This repository is a Blood package (`package.blood`; the local toolchain uses
that manifest filename rather than `Blood.toml`).

Requires a Blood toolchain that supports `package.blood` packages (tested with
0.0.28).

```sh
# Build a binary named `bv`
blood build -o bv

# Optional: install it on your PATH
install -m 755 bv ~/.local/bin/bv
```

Run directly from source during development:

```sh
blood run -- --help
```

Verify everything:

```sh
blood check
blood test
```

## Usage

```text
bv [path]                     Smart default: list a directory, read a file
bv list [path]                List directory contents (alias: ls)
bv read <file...>             Print files to stdout (alias: cat)
bv touch <file...>            Create files or update timestamps (alias: new, mk)
```

### Smart defaults

```sh
bv              # same as: bv list .
bv src/         # directory -> bv list src/
bv README.md    # file      -> bv read README.md
bv missing.txt  # NotFound, with a hint to run: bv touch missing.txt
```

### `bv list [path]` / `bv ls`

Lists directory entries sorted with directories first, then alphabetically by
name.

| Flag | Meaning |
| --- | --- |
| `-a`, `--all` | Include hidden entries (dot-prefixed names and OS hidden attributes). |
| `-l`, `--long` | Detailed table: permissions/attributes, human-readable size, UTC modified date, name. |
| `-t`, `--tree` | Recursive tree view. |
| `-d`, `--depth <n>` | Maximum tree recursion depth (`0` shows only the root). |
| `--no-color` | Force ANSI styling off. |

Short boolean flags can be bundled (`-la`), and `--depth=2` / `-d2` forms are
accepted.

```sh
bv list -la
bv list --tree --depth 2 src
```

Color is enabled only when stdout is a TTY, `--no-color` is not present, and
neither `NO_COLOR` nor `TERM=dumb` disables it.

### `bv read <file...>` / `bv cat`

Reads one or more files in order. Text is emitted byte-for-byte; `-n` numbers
lines continuously across files using right-aligned numbers.

| Flag | Meaning |
| --- | --- |
| `-n`, `--number` | Prefix lines with right-aligned line numbers and a tab. |
| `-h`, `--head <n>` | Print only the first `n` lines of each file. |
| `-t`, `--tail <n>` | Print only the last `n` lines of each file. |
| `-f`, `--force` | Print binary files instead of reporting an error. |
| `--no-color` | Force ANSI styling off (read output is plain text). |

If `--head` and `--tail` are both given, the tail is taken from the head
selection. Files containing NUL bytes or invalid UTF-8 are treated as binary:
without `--force`, `bv` prints a warning and exits non-zero.

```sh
bv read -n src/main.blood
bv read -h 20 README.md
bv cat a.txt b.txt
bv read --force image.bin > copy.bin
```

### `bv touch <file...>` / `bv new` / `bv mk`

Creates empty files if missing, or updates both access and modification
timestamps to the current time if they exist.

| Flag | Meaning |
| --- | --- |
| `-p`, `--parents` | Recursively create missing parent directories before creating the file. |
| `-c`, `--no-create` | Only update timestamps on existing files; silently skip missing ones. |

```sh
bv touch notes.txt
bv touch -p build/logs/out.log
bv touch -c keep-only-existing.txt
```

### Global flags

| Flag | Meaning |
| --- | --- |
| `--help` | Print the usage summary and exit 0. |
| `--version` | Print `bv 0.1.0 (bvein)` and exit 0. |

Use `--` to treat remaining arguments as paths even if they start with `-`.

## Error handling and exit codes

All commands share one structured error type (`CliError`):

- `NotFound`
- `PermissionDenied`
- `IsDirectory`
- `BinaryFileWarning`
- `InvalidArgs`
- `Io` (other filesystem errors)

Failures are caught at the top level, printed cleanly to stderr, and mapped to
exit code `1`. Success prints the requested output and exits `0`.

## Architecture

```text
package.blood            Package manifest (name: bvein, entry: bvein.main)
src/
  main.blood             Entry point, effect wiring, error-to-exit mapping
  cli.blood              Argument parser, aliases, smart-default resolution
  effects.blood          FileSystem, Terminal, Clock effects + CliError + live layers
  platform.blood         Path helpers, size/time formatting, POSIX/Windows attributes, ANSI
  commands/
    mod.blood            Command dispatcher
    list.blood           Standard, long, and tree views
    read.blood           Line selection/numbering and binary guard
    touch.blood          Create, update timestamps, -p / -c handling
tests/
  integration.blood      End-to-end tests with MemFs, Capture, and Test clock layers
```

Tests replace the live layers with in-memory standard-library layers
(`std.sys.MemFs`, `std.sys.Stdio.Capture`, `std.sys.Clock.Test`,
`std.sys.Env.Test`) while exercising the same command code through
`bvein.run_with_args`.
