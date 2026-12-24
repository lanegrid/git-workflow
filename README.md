# git-workflow

[![Crates.io](https://img.shields.io/crates/v/git-workflow.svg)](https://crates.io/crates/git-workflow)
[![License](https://img.shields.io/crates/l/git-workflow.svg)](https://github.com/lanegrid/git-workflow#license)

**Git guardrails for AI coding agents.**

A CLI that wraps common git workflows with safety checks and clear state feedback—designed so AI agents (and humans) can operate git repositories without footguns.

## Why?

AI coding agents like Claude Code are powerful, but git is full of sharp edges:

- Branching from stale `main` → merge conflicts later
- Forgetting to check PR status before deleting branches → lost work
- Running `git pull` on a diverged branch → unexpected merge commits
- Deleting protected branches → disaster

`git-workflow` solves this by providing:

| Problem | gw Solution |
|---------|-------------|
| Stale branches | Fetches before anything that depends on remote state |
| Accidental deletions | Type-safe branch protection |
| Unclear state | `gw status` shows exactly what to do next |
| Diverged branches | Fast-forward only, with clear error + hints |
| Context switching | `gw pause` / `gw abandon` for clean exits |

## For AI Agents

`git-workflow` is designed to give AI agents the context they need to make good decisions:

```
$ git-workflow status
ℹ Branch: feature/add-auth
ℹ PR: #42 (open, 2 commits ahead)
✓ Working directory: clean
→ Next: ready to push or create PR
```

The structured output and `→ Next:` hints make it easy for agents to understand repository state and choose appropriate actions.

### Claude Code Integration

Add to your project's `CLAUDE.md`:

```markdown
## Git Workflow

Use `git-workflow` commands for git operations:

- `git-workflow new feature/name` - Create branch from origin/main (auto-fetches); `--stack` bases on the current branch for stacked PRs
- `git-workflow status` - Check state and see next action
- `git-workflow pause "message"` - Save WIP and switch context
- `git-workflow cleanup` - Delete merged branch safely
- `git-workflow sync` - Bring the branch up to date with its base (main, or the stacked parent)
- `git-workflow open` - Open the current branch's PR in the browser
- `git-workflow await` - Watch the PR to completion (CI → merge), then clean up
```

### Agent skills

`skills/git-workflow` is an [Agent Skill](https://code.claude.com/docs/en/skills) that teaches an agent this workflow: reading `gw status`, the pr and trunk flows, stacked PRs, `gw await`, and worktree pools for parallel agents.

Link it into your user-level skills directory (Claude Code reads `~/.claude/skills`, Codex `~/.agents/skills`):

```bash
ln -s "$PWD/skills/git-workflow" ~/.claude/skills/git-workflow
```

## Quick Start

```bash
# Install
cargo install git-workflow

# Start work
git-workflow new feature/user-auth
# → Creates branch from latest origin/main

# Check status anytime
git-workflow status
# → Shows state + suggested next action

# Clean up after merge
git-workflow cleanup
# → Verifies PR merged, deletes branch, returns home
```

## Commands

| Command | Description |
|---------|-------------|
| `git-workflow new <branch>` | Create branch from `origin/main` (fetches first); refuses off home unless `--stack` |
| `git-workflow new <branch> --stack` | Stack a new branch on the current branch (for stacked PRs) |
| `git-workflow status` | Show state and suggested next action |
| `git-workflow home` | Return to home branch, sync with origin |
| `git-workflow sync` | Rebase onto the latest base; restack onto `main` after confirming the parent was integrated; resume an interrupted sync |
| `git-workflow sync --keep-work` | Save staged, unstaged, and untracked work locally; sync committed history, then restore work and staging |
| `git-workflow sync --finish-work` | Acknowledge manual restoration after resolving saved-work conflicts |
| `git-workflow sync --abort` | Roll back an interrupted sync before publication, preserving the original head and dependencies |
| `git-workflow open` | Open the current branch's PR in the browser |
| `git-workflow await` | Watch the PR until merged/closed, then clean up |
| `git-workflow cleanup [branch]` | Delete merged branch (checks PR status) |
| `git-workflow pause [msg]` | WIP commit + return home |
| `git-workflow abandon` | Discard changes + return home |
| `git-workflow undo` | Soft reset last commit |

> **Tip**: `gw` is available as a shorthand alias (e.g., `gw status`).

### Opening PRs in the browser

`gw open` looks up the PR for the current branch with `gh` and opens its URL.
The program used to open the URL is resolved in this order:

1. `$GW_OPEN_URL_CMD` — gw-specific override
2. `$OPEN_URL_CMD` — generic override (shared with other tooling)
3. OS default — `open` (macOS) or `xdg-open` (Linux)

Set `GW_OPEN_URL_CMD`/`OPEN_URL_CMD` to a script that takes the URL as `$1`.
This keeps environment-specific behavior (e.g. a dedicated Chrome profile) in
your dotfiles instead of the CLI. Example:

```bash
# ~/.config/fish/config.fish (or your shell's rc)
set -gx GW_OPEN_URL_CMD "$HOME/dotfiles/scripts/open-chrome-pr.sh"
```

### Watching a PR to completion

`gw await` is the closing bookend of the workflow. Run it from your feature
branch and it watches the PR until it reaches a terminal state, then cleans up:

1. **Wait for CI** — `gh pr checks --watch` (skip with `--no-wait`)
2. **Watch for merge** — polls the PR state every `--interval` seconds (default 30)
3. **On merge** — sends a notification, then runs `gw cleanup` (skip with `--no-cleanup`)

```bash
gw await                 # wait for CI + merge, then cleanup
gw await --open          # also open the PR in the browser first
gw await --no-cleanup    # stop after merge, leave cleanup for later
gw await --no-wait       # skip CI wait, just watch for merge
```

It is designed to run unattended (e.g. as a background task). The merge
notification is delegated to `$GW_NOTIFY_CMD` (called as `$GW_NOTIFY_CMD
"<message>"`), keeping platform-specific notification logic in your dotfiles:

```bash
# A script that pops a macOS notification, for example:
set -gx GW_NOTIFY_CMD "$HOME/dotfiles/scripts/notify.sh"
```

If `GW_NOTIFY_CMD` is unset, the notification step is simply skipped.

### Choosing a flow: PR or trunk

`gw.flow` in git config says how changes reach the default branch, and
`gw status` shows it (`Flow: pr (default)` or `Flow: trunk (gw.flow)`):

| `gw.flow` | On the default branch, `gw status` suggests |
|-----------|---------------------------------------------|
| `pr` (default, also when unset) | `gw new <branch>`. Every change goes through a feature branch and a PR |
| `trunk` | commit → `git push` right there; `git pull --rebase` when diverged (never a force push) |

Feature branches behave the same under both flows, so a trunk repo can still
open a PR with `gw new` for a change that wants review. A worktree's home branch
is never treated as the trunk.

It is plain git config, so any scope works:

```bash
git config gw.flow trunk                 # this repository only

# ~/.gitconfig: every repository under a directory
[includeIf "gitdir:~/dotfiles/"]
  path = ~/.gitconfig.trunk              # a file containing: [gw] flow = trunk
```

### Safety Features

- **Auto-fetch**: `new`, `status`, `sync`, `home`, `pause`, `abandon`, `cleanup` fetch from origin first
- **Protected branches**: Cannot delete `main`, `master`, or home branch
- **PR verification**: `cleanup` checks GitHub PR status before deletion
- **Uncommitted work**: `cleanup` stops on staged or unstaged changes. Untracked files do not block it — they stay in the working tree and come along to the home branch; it stops, changing nothing, only when the home branch tracks the same path
- **Stack dependencies**: `cleanup` defers deletion for recorded local children or open child PRs. `new`, `sync`, and `cleanup` coordinate across linked worktrees; interrupted syncs retain a recovery journal. See [stack safety, recovery, and remaining limitations](docs/stack-safety.md).
- **Fast-forward only**: `sync`/`home` refuse to create merge commits on diverged home branches; feature branches are rebased, never merged
- **Unambiguous base**: `new` auto-bases on `origin/main` only from home; elsewhere it requires `--stack`. A dirty tree is carried on the current HEAD, so creating a branch never hits a merge conflict

## Git Worktree Support

Works seamlessly with git worktrees. Each worktree has its own "home branch":

```bash
# Main repo → home is 'main'
# Worktree → home is the worktree's branch

git worktree add ../feature-x feature-x
cd ../feature-x
git-workflow status  # Home: feature-x
```

### Worktree Pool

Pre-warm a pool of ready-to-use worktrees for AI agent teams. Instead of each agent spending 1-2 minutes on `git worktree add` + project setup, they acquire a pre-built worktree in ~10ms.

```bash
# Pre-create 5 worktrees from origin/main
gw worktree pool warm 5

# Agent acquires a worktree (prints path to stdout)
path=$(gw worktree pool acquire)
cd "$path" && # do work...

# Agent releases when done (resets to clean state)
gw worktree pool release          # auto-detects from cwd
gw worktree pool release pool-001 # or by name

# Check pool state
gw worktree pool status
# Pool: 4 available, 1 acquired, 5 total
#
# NAME         STATUS       PID      PATH
# pool-001     acquired 12345   /path/.worktrees/pool-001
# pool-002     available -       /path/.worktrees/pool-002
# ...

# Tear down everything
gw worktree pool drain
```

| Command | Description |
|---------|-------------|
| `gw worktree pool warm <n>` | Pre-create N available worktrees |
| `gw worktree pool acquire` | Claim a worktree (prints path to stdout) |
| `gw worktree pool release [id]` | Reset and return worktree to pool |
| `gw worktree pool status` | Show pool state |
| `gw worktree pool drain [--force]` | Remove all pool worktrees |

**Setup hook**: Place an executable at `.gw/setup` to run project-specific initialization (e.g., `npm install`) on each worktree. It receives the worktree path as `$1`.

## Prerequisites

- Git
- [GitHub CLI (gh)](https://cli.github.com/) - Required for `cleanup` and `sync`

## Installation

```bash
# Quick install (macOS/Linux)
curl -fsSL https://github.com/lanegrid/git-workflow/releases/latest/download/install.sh | sh

# With Cargo
cargo install git-workflow

# From source
git clone https://github.com/lanegrid/git-workflow.git
cd git-workflow
cargo install --path .
```

Pre-built binaries are available for:
- macOS (Intel & Apple Silicon)
- Linux (x64 & ARM64)
- Windows (x64)

## License

MIT OR Apache-2.0

## Contributing

Contributions welcome! Please submit a Pull Request.

### Sync while work is in progress

Use `gw sync --keep-work` to stay on your branch and update its base without
committing unfinished changes. Only committed history is pushed. Staged,
unstaged, and untracked changes are saved locally and restored with their index
state when possible; ignored files are excluded. A sync that requires no update
does not save or rewrite your work.

If a committed-history rebase conflicts, resolve it and run
`git rebase --continue`, then `gw sync`. Before publication, you can instead
run `git rebase --abort` followed by `gw sync --abort`; saved work is restored.

If **work restoration** fails, sync exits unsuccessfully and retains a backup
at the `refs/gw/sync-work/...` reference printed in the error. The rebase has
already finished. Inspect the backup with
`git stash show -p --include-untracked <reference>`, resolve/restore the files,
and run `gw sync --finish-work`. That command acknowledges your manual
restoration and removes the backup and recovery journal. It refuses unresolved
index conflicts. Stage state may need manual reconstruction after conflicts.
For an untracked path collision, recover the original file with
`git show <reference>^3:<path>` and reconcile it with the new tracked file.

Interrupted syncs resume with `gw sync` in the original worktree, including after
push failures. Once restoration has started, retrying will not apply the saved
changes twice: review the files and explicitly use `--finish-work` if needed.
