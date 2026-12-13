# Nexus

TUI session manager for [Claude Code](https://docs.anthropic.com/en/docs/claude-code), [OpenAI Codex](https://developers.openai.com/codex/cli/), and [Pi](https://pi.dev/).

![CI](https://github.com/markx3/nexus-tui/actions/workflows/ci.yml/badge.svg)

![screenshot](assets/screenshot.png)

Nexus gives you a persistent, organized workspace for managing multiple coding-agent sessions. It wraps each session in a tmux pane with a live terminal preview, groups sessions by project, and lets you switch between them instantly — all in a single terminal window.

## Features

- **Live terminal preview** — see Claude Code output in real-time without switching windows, with a live cursor that tracks where you're typing
- **Session grouping** — organize sessions by project via config or on-the-fly
- **8 color themes** — cycle with `Alt+t`, persisted across restarts
- **Session lifecycle** — create, rename, move, delete, and kill sessions from the TUI or CLI
- **Claude, Codex, or Pi** — choose which coding agent to run for each new session
- **Worktree isolation** — optionally create a dedicated git worktree per session for branch-level isolation
- **Session resume** — automatically detects Claude Code, Codex, and Pi session IDs so relaunched sessions resume where they left off
- **Codex sandbox and approvals** — fresh and resumed Codex sessions launch with `--no-daemon --sandbox workspace-write --ask-for-approval on-request`, bypassing the shared background server and overriding the sandbox and approval settings in your Codex config. Codex decides when to request approval.
- **Claude bypass permissions ready** — Claude sessions launch with `--allow-dangerously-skip-permissions`, so you can select "bypass permissions" mode from inside Claude Code (Shift+Tab) when you want it; it is not enabled automatically
- **Claude session names** — Claude sessions launch with `--name <tmux name>`, so Claude Code shows the Nexus session's name in its prompt box, `/resume` picker and terminal title, and hooks receive it as `session_title`. Renaming a session in Nexus takes effect in Claude on its next launch, including a resumed one (`--name` replaces the title Claude stored for it), from both the TUI and `nexus launch`. Each launch sets the name, so a title set inside Claude (`/rename`) is replaced by the Nexus name on the next launch. The name is unique among sessions but not permanent: it follows Nexus renames, and gets a `-2`/`-3` suffix when the requested name is taken (`nexus rename` prints the tmux name it picked). Needs a Claude Code version with `--name` (`claude --help` lists it; 2.1.346 has it). With an older `claude`, the session exits as soon as it starts
- **CLI + JSON output** — scriptable interface for all operations (`nexus list --json`)
- **Lazygit integration** — open lazygit in any session's working directory with `Alt+l`
- **Editor integration** — open your editor in any session's working directory with `Alt+v`
- **Text selection** — click+drag in the session panel to select and copy text (via OSC 52)
- **Fullscreen session** — `Alt+z` attaches to the session's tmux pane full-screen (no TUI chrome) for clean native-terminal copy/paste; press `Alt+z` again (or `Ctrl+Q`) to return
- **Feedback detection** — pulses a session row when Claude is waiting for permission or confirmation, or when Pi heuristically appears to be asking for user input (Pi detection is intentionally broad and may occasionally produce false positives)

## Install

Requires [tmux](https://github.com/tmux/tmux), a [Rust toolchain](https://rustup.rs/), and at least one supported coding-agent CLI (`claude`, `codex`, or `pi`) on your `PATH`.

```sh
# From GitHub
cargo install --git https://github.com/markx3/nexus-tui

# From source
git clone https://github.com/markx3/nexus-tui.git
cd nexus-tui
cargo install --path .
```

Optional: [lazygit](https://github.com/jesseduffield/lazygit) for the `Alt+l` git integration.
Optional: `nvim` or `vim` for the `Alt+v` editor integration (or set `$EDITOR`).

## Usage

### TUI Mode

Run `nexus` with no arguments to launch the interactive dashboard.

```sh
nexus
```

The TUI shows a session tree on the left and a live terminal preview on the right. All Nexus controls use the **Alt+key** namespace — every other key is forwarded directly to the embedded coding-agent session.

### Keybindings

| Key | Action |
|-----|--------|
| `Alt+q` | Quit Nexus |
| `Alt+h` / `Alt+?` | Toggle help overlay |
| `Alt+j` | Cursor down |
| `Alt+k` | Cursor up |
| `Alt+Enter` | Toggle expand/collapse group |
| `Alt+n` | New session |
| `Alt+g` | New group |
| `Alt+r` | Rename selected item |
| `Alt+m` | Move session to group |
| `Alt+d` | Delete selected item |
| `Alt+x` | Kill tmux session (mark detached) |
| `Alt+H` | Toggle past/dead sessions |
| `Alt+t` / `Alt+T` | Cycle theme forward/backward |
| `Alt+l` | Open lazygit in session cwd |
| `Alt+v` | Open editor ($EDITOR/nvim/vim) in session cwd |
| `Alt+p` | Session finder (fuzzy search) |
| `Alt+z` | Fullscreen (attach) the session — press `Alt+z` (or `Ctrl+Q`) to return |

**Scrolling:**

| Key | Action |
|-----|--------|
| `Shift+Up/Down` | Scroll live view line-by-line |
| `Shift+PageUp/PageDown` | Scroll live view by 10 lines |
| Mouse scroll | Scroll live view or conversation log |
| Click+drag (session panel) | Select text and copy to clipboard |
| `Up/Down/PageUp/PageDown` | Scroll conversation log (dead/detached sessions) |

### CLI Mode

Most subcommands support `--json` for machine-readable output.

```sh
nexus list                           # List active sessions
nexus list --all                     # Include dead/past sessions
nexus show <id>                      # Show session details (ID prefix supported)
nexus new <name>                     # Create and launch a new session
nexus new <name> -c /path -g mygroup # With cwd and group
nexus new <name> -w                  # Create with an isolated git worktree
nexus new <name> --agent codex       # Create and launch a Codex session
nexus new <name> --agent pi          # Create and launch a Pi session
nexus launch <id>                    # Launch/resume a session in tmux
nexus kill <name>                    # Kill a running tmux session
nexus groups                         # List configured groups
nexus send <name> <text>             # Send text to a tmux session
nexus capture <name>                 # Capture pane contents
nexus capture <name> --strip         # Capture without ANSI codes
nexus delete <id>                    # Delete a session from the database
nexus delete <id> --remove-worktree  # Also clean up the git worktree
nexus rename <id> <name>             # Rename a session
nexus move <id> --group <name>       # Move session to a group
nexus group-create <name>            # Create a new group
nexus update                         # Update nexus to the latest version
```

Session working directories must already exist. Nexus expands `~` and resolves the directory to a canonical absolute path before creating a session; invalid paths are rejected instead of falling back to Nexus's startup directory.

## Configuration

Nexus reads its config from `~/.config/nexus/config.toml`. All fields are optional.

```toml
[general]
# db_path = "~/.local/share/nexus/nexus.db"  # default

[tmux]
# socket_name = "nexus"  # default; uses `tmux -L nexus`

# Define groups for organizing sessions
[[groups]]
name = "work"

[[groups]]
name = "personal"
```

### Groups

Groups organize your sessions in the tree view. Create them in the config file or on-the-fly with `Alt+g` in the TUI or `nexus group-create` from the CLI.

### Themes

8 built-in themes, cycled with `Alt+t` / `Alt+T`. Your selection is persisted.

| # | Theme |
|---|-------|
| 0 | Current Baseline |
| 1 | Outrun Sunset |
| 2 | Cyberpunk 2077 |
| 3 | Blade Runner 2049 |
| 4 | Neon Deep Ocean |
| 5 | Synthwave Nights |
| 6 | Retrowave Pure *(default)* |
| 7 | Matrix Phosphor |

### Worktree Isolation

When creating a session in a git repo, Nexus can create a dedicated git worktree so each session works on an isolated branch. In the TUI, you'll be prompted with "Isolate in git worktree? (y/n)" after entering a CWD that is a git repo. From the CLI, use `nexus new <name> -w`.

Worktree sessions show a branch badge (e.g., `[my-app/fix-bug]`) in the session tree. When deleting a worktree session, you'll be prompted with `y` (delete both), `n` (cancel), or `s` (session only, keep worktree on disk).

**Branch prefix:** By default, worktree branches are prefixed with the repo directory name (e.g., `my-app/fix-bug`). You can override this globally in `~/.config/nexus/config.toml` or per-repo in `.nexus.toml` at the repo root:

```toml
# ~/.config/nexus/config.toml (global)
[worktree]
branch_prefix = "team"    # all repos: team/fix-bug
```

```toml
# .nexus.toml (per-repo, overrides global)
[worktree]
branch_prefix = "custom"  # this repo: custom/fix-bug
# branch_prefix = ""      # or disable prefix entirely: fix-bug
```

**Branch base:** By default, new worktree branches start from your remote's default branch (`origin/main` for most repos), fetched immediately beforehand. This keeps a new session from inheriting whatever the primary checkout happened to have checked out — a stale `main`, an unrelated feature branch, or a detached HEAD.

Nexus never modifies your primary checkout. It fetches (a read-only operation that touches only remote-tracking refs) and passes the resulting commit to `git worktree add` as the start point. It never runs `git pull`, `checkout`, or `merge` in your working tree, so a dirty or mid-rebase primary checkout is fine.

```toml
# ~/.config/nexus/config.toml (global)
[worktree]
base = "auto"     # default: the remote's default branch
fetch = true      # default: fetch the base before branching
```

```toml
# .nexus.toml (per-repo, overrides global)
[worktree]
base = "origin/develop"   # a specific remote branch
# base = "upstream/main"  # useful in forks
# base = "release/2.x"    # any local branch, tag, or commit
# base = "HEAD"           # branch from the primary checkout, as Nexus did before
fetch = false             # skip the network; use local refs only
```

| `base` value | Start point |
|---|---|
| `auto` (default) | The default branch of `origin`, or of the first remote if there is no `origin`. Falls back to `HEAD` when the repo has no remotes. |
| `HEAD` | Whatever the primary checkout has checked out. |
| `<remote>/<branch>` | That remote branch, fetched first unless `fetch = false`. |
| anything else | Treated as a local revision — a branch, tag, or commit SHA. |

If the fetch fails (offline, VPN down, credentials needed), worktree creation still succeeds: Nexus falls back to the local remote-tracking ref, or to `HEAD` if there isn't one, and reports what it used in the status bar. Fetches run with `GIT_TERMINAL_PROMPT=0` and no stdin, so they never block on a terminal credential prompt, and they time out after 30 seconds. Your existing credential helper still works normally, which is how private remotes stay fetchable.

### Worktree Hooks

Nexus can run custom scripts when creating or tearing down worktrees. If a hook is configured, Nexus delegates the entire operation to it instead of running `git worktree add`/`remove`.

**Resolution priority** (first match wins):

1. Per-repo `.nexus.toml` — paths resolved relative to the repo root
2. Global `~/.config/nexus/config.toml` — absolute paths or `~/`-prefixed
3. Convention: `{repo_root}/.nexus/on-worktree-create` and `.nexus/on-worktree-teardown`

If a configured path is invalid (missing, not executable, symlink), Nexus does **not** fall through to the next level — the hook is skipped entirely. This prevents accidentally running a convention hook when you intended a specific one.

```toml
# ~/.config/nexus/config.toml (global)
[worktree]
on_create = "~/scripts/wt-create.sh"
on_teardown = "~/scripts/wt-teardown.sh"
```

```toml
# .nexus.toml (per-repo, overrides global)
[worktree]
on_create = "scripts/wt-create.sh"      # relative to repo root
on_teardown = "scripts/wt-teardown.sh"
```

**Environment variables** passed to hooks:

| Variable | Description |
|---|---|
| `NEXUS_WORKTREE_PATH` | Target worktree directory |
| `NEXUS_BRANCH` | Git branch name |
| `NEXUS_SESSION_NAME` | Nexus session name (empty on teardown) |
| `NEXUS_REPO_ROOT` | Repository root path |
| `NEXUS_BASE_REF` | Resolved base commit for the new branch (empty when branching from `HEAD`) |

**Constraints:**

- Hooks must be regular files (symlinks and directories are rejected)
- Hooks must have the executable bit set
- Per-repo hook paths must not contain `..` (path traversal outside the repo root is rejected)
- Hooks time out after 60 seconds (process group is killed)
- The environment is scrubbed — only `PATH`, `HOME`, `SHELL`, `USER`, `LANG`, `TERM` plus the `NEXUS_*` variables above are available
- Create hooks **must** create the directory at `$NEXUS_WORKTREE_PATH` or Nexus will report an error

**Example hook:**

```bash
#!/usr/bin/env bash
set -euo pipefail
git -C "$NEXUS_REPO_ROOT" worktree add "$NEXUS_WORKTREE_PATH" -b "$NEXUS_BRANCH" ${NEXUS_BASE_REF:+"$NEXUS_BASE_REF"}
cp "$NEXUS_REPO_ROOT/.env.example" "$NEXUS_WORKTREE_PATH/.env" 2>/dev/null || true
```

### Auto-Update

Nexus checks for updates on startup (at most once per hour) by comparing your local build against the upstream git repo. If a newer version is available, an **UPDATE** badge appears in the top bar. Run `nexus update` to pull the latest code and rebuild.

The update check uses the source directory from your original `cargo install --path .` build. If the source directory no longer exists, the check is silently skipped.

## Terminal Setup (macOS)

Nexus uses **Alt+key** shortcuts for navigation and commands. On macOS, the Option key produces special characters by default (e.g., Option+M types `µ`) instead of the Alt/Meta sequences that terminal applications expect.

You **must** configure your terminal to treat Option as Meta/Alt, or Alt keybindings will not work.

### Ghostty

Add to `~/.config/ghostty/config`:

```
macos-option-as-alt = true
```

Restart Ghostty after changing this setting.

### iTerm2

Settings > Profiles > Keys > General > Left Option key: **Esc+**

(Repeat for Right Option key if desired.)

### Terminal.app

Settings > Profiles > Keyboard > **Use Option as Meta key**

### Kitty

Add to `~/.config/kitty/kitty.conf`:

```
macos_option_as_alt yes
```

### Alacritty

No configuration needed -- Alacritty treats Option as Alt by default on macOS.

### WezTerm

Add to `~/.config/wezterm/wezterm.lua`:

```lua
config.send_composed_key_when_left_alt_is_pressed = false
config.send_composed_key_when_right_alt_is_pressed = false
```

## Platform Support

- **macOS** — primary development platform, fully supported
- **Linux** — supported (tmux + standard terminal required)
- **Windows** — not supported (tmux dependency)

## Notes

- Nexus uses a dedicated tmux socket (`tmux -L nexus`). Sessions created in your default tmux server won't appear in Nexus, and vice versa.
- Data is stored in SQLite at `~/.local/share/nexus/nexus.db` with WAL mode.
- If Nexus crashes and won't restart due to a stale lock, remove `~/.cache/nexus/nexus.lock`.

## License

[MIT](LICENSE)
