# CLAUDE.md

## Project Overview

**fetch.fish** is a pure Fish shell system information display tool — a Fish-native alternative to neofetch, pfetch, fastfetch, and macchina. It displays system info (OS, kernel, uptime, CPU, memory, etc.) alongside an ASCII fish logo when opening a new shell.

Status: **Work in progress** (early development).

## Repository Structure

```
fetch.fish/
├── conf.d/
│   └── fetch.fish       # Shell initialization: hooks fetch into fish_greeting
├── functions/
│   └── fetch.fish       # Main fetch function + all helper functions
├── LICENSE              # MIT
└── README.md
```

This follows the standard **Fish shell plugin layout**:
- `conf.d/` — Scripts sourced on shell startup (only in interactive mode)
- `functions/` — Autoloaded function definitions

## Key Files

### `functions/fetch.fish`
The core of the project. Contains:
- **`fetch`** — Main entry point. Builds ASCII art + info panel and prints them side-by-side.
- **`get_hostname`** — Hostname detection with fallbacks (`hostname` cmd → `/etc/hostname` → "Unknown")
- **`get_os_info`** — OS detection via `/etc/os-release` (Linux), `sw_vers` (macOS), or `uname`
- **`get_uptime`** — Uptime from `/proc/uptime` (Linux) or `uptime` command (fallback)
- **`get_cpu_info`** — CPU info from `/proc/cpuinfo` (Linux) or `sysctl` (macOS)
- **`get_memory_info`** — Memory from `/proc/meminfo` (Linux) or `sysctl` (macOS)

### `conf.d/fetch.fish`
Hooks the `fetch` command into `fish_greeting` so it runs on every new interactive shell. Preserves any existing greeting function by copying it before wrapping.

## Development Conventions

### Language & Style
- **Pure Fish shell** — no Bash, no compiled binaries
- Use `set -l` for local variables, `set -g` for globals
- Use `command -q` to check command availability
- Use `test -f` for file existence checks
- Use Fish builtins (`math`, `string`) over external tools when possible
- Cross-platform support: always provide fallbacks (Linux primary, macOS secondary, generic fallback)

### Code Organization
- All functions live in a single file (`functions/fetch.fish`)
- Helper functions are defined at the top level (not nested) so Fish can autoload them
- Each helper handles its own platform detection and fallback logic

### Patterns
- Color variables are set once at the top of `fetch` and reused
- Info-gathering functions return a single line of text via `echo`
- Platform detection follows: check Linux-specific paths first → macOS → generic fallback

## Build & Test

- **No build step** — pure shell scripts, no compilation
- **No test framework** currently configured
- **No CI/CD pipeline** currently configured
- To test manually: copy/symlink `conf.d/` and `functions/` into `~/.config/fish/` and open a new shell, or run `source functions/fetch.fish && fetch`

## Dependencies

**Runtime requirements:**
- Fish shell (uses `$FISH_VERSION`, `set_color`, `string`, `math` builtins)
- Standard Unix utilities: `whoami`, `uname`, `grep`, `cut`, `awk`, `sed`, `head`

**Platform-specific paths:**
- Linux: `/proc/uptime`, `/proc/cpuinfo`, `/proc/meminfo`, `/etc/os-release`, `/etc/hostname`
- macOS: `sw_vers`, `sysctl`

## Installation

Compatible with Fish plugin managers (Fisher, etc.) via the standard directory layout. Manual install:

```fish
# Clone into Fish config
git clone <repo> ~/.config/fish/plugins/fetch.fish
# Or symlink individual files into conf.d/ and functions/
```

## Git Workflow

- Main branch: `main`
- Commit messages are short and descriptive (imperative mood)
- Linear commit history
