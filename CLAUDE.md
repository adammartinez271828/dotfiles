# CLAUDE.md

## What this repo is

Personal dotfiles (bash, git, tmux, vim, Claude Code) plus a `bin/` of personal scripts, deployed to `~` with GNU stow. It is not an application: there is no build and no test suite. `README.md` covers installation, the package table and which host files hold what; `bin/README.md` covers `claude-rc`.

The GitHub repo is public. Keep secrets, tokens and private host details out of files, commit messages and PRs.

## This checkout is live

Files in `~` are symlinks into the deployed checkout, so an edit there changes the running config immediately. Switching branch, stashing or restoring files does too. So make changes in a separate worktree by default (`git worktree add -b <branch> <path outside the repo>`), and edit the deployed checkout directly only when the user wants the change live at once.

Do not run `./install.sh` without `-n`, or `stow` without `--simulate`, against the user's home directory. Commit the repo change, tell the user which command deploys it, and stop: they review the diff before anything touches `~`.

## Checking a change

Run what matches the files you touched, from the repo root:

```bash
shellcheck install.sh bin/.local/bin/claude-rc   # scripts; expected to pass with no output
bash -n bash/.bash_aliases                       # syntax-check a bash/ file (one file per call)
git config -f git/.gitconfig --list              # the gitconfig parses
stow --simulate --target="$(mktemp -d)" <package>   # after adding, moving or removing files: lists the links, changes nothing in ~
```

`./install.sh -n` simulates against the real `~`, so it is only useful in the deployed checkout. In a worktree it reports "not owned by stow" for every deployed file and aborts, which says nothing about the change. It exits 0 either way, so read its output.

`shellcheck` reports existing warnings on the files in `bash/`; they are not a gate. There is no safe automatic check for `.vimrc` (loading it can download vim-plug), `.tmux.conf`, or the runtime behaviour of `claude-rc` (it starts real servers); say so and let the user try them.

Commands the user runs to deploy:

```bash
./install.sh                 # everything: stow all packages, hook ~/.bashrc, install vim plugins
stow -R <package>            # one package, after adding or removing a file in it
```

## Conventions and invariants

- **Packages mirror `~`.** `bash/.bash_aliases` becomes `~/.bash_aliases`, `git/.config/git/ignore` becomes `~/.config/git/ignore`. To add a dotfile, create it at the mirrored path inside the right package; there is no file list to update. A new package (top-level directory) must be added to `PACKAGES` in `install.sh` and to the table in `README.md`. `docs/` is not a package.
- **Everything inside a package gets linked into `~`.** Do not put a `CLAUDE.md` or notes in one: `bash/CLAUDE.md` would become `~/CLAUDE.md`. `bin/README.md` is excluded by `bin/.stow-local-ignore`.
- **`.stowrc` forces `--no-folding`.** Stow links individual files and leaves `~/.vim`, `~/.config/git`, `~/.claude`, `~/.claude/skills` as real directories. This is what keeps vim-plug's `~/.vim/plugged`, anything git writes to `~/.config/git`, and Claude's credentials and history out of the repo. Never remove it.
- **`install.sh` uses `stow --adopt`.** A pre-existing real file in `~` is moved into the repo, overwriting the repo's copy, and shows in `git status`. The intended follow-up is `git checkout -- .`, which would also discard any other uncommitted edits, so a real run exits 1 before changing anything if tracked files have staged or unstaged changes. Untracked files do not block it, and `-n` skips the check.
- **Bash loading chain:** `~/.bashrc` (host-specific, never tracked, never overwritten; install.sh appends one guarded source line) sources `.bash_dotfiles`, which adds `~/.local/bin` to PATH once and sources `.bash_aliases`, which chains `.bash_python_aliases` then `.bash_functions`. New aliases go in `.bash_aliases`, general functions in `.bash_functions`, python tooling (`venv`, `activate`) in `.bash_python_aliases`. Exported environment belongs in the host's `~/.bash_profile`, not in anything tracked here.
- **Git:** the global ignore is `git/.config/git/ignore`, git's default excludes path, so `.gitconfig` sets no `core.excludesfile`. Keep it short; global ignores hide files in every repo. Per-host git settings go in the untracked `~/.gitconfig.local`, which `.gitconfig` includes; never add host-specific values to the tracked file.
- **Vim:** `.vimrc` bootstraps vim-plug itself on first run (needs curl). Plugins are declared between `plug#begin` and `plug#end`. The user installs them headlessly with `vim -es -u ~/.vimrc -i NONE -c 'PlugInstall --sync' -c qa`.
- **Claude:** `claude/.claude/` tracks only `skills/`. `~/.claude/settings.json` is intentionally untracked (written by `/config` and `/auto-mode-setup`, per-machine, no user-level local override exists). Do not add it back.
- **tmux:** the prefix is `C-a`, and `C-b` is unbound. Key hints in scripts and docs must say `C-a`.

## bin/.local/bin/claude-rc

Wraps `claude remote-control` in detached tmux sessions named `rc-<folder>`, one per project folder. Points to preserve when editing it:

- It injects `--name <folder>` and `--spawn same-dir` unless the caller passes them. Without `--spawn` the underlying command prompts interactively and hangs in the background.
- `stop` sends Ctrl+C rather than killing, so sessions stay resumable; it kills only after 10 seconds.
- It refuses to start in `$HOME`, because Claude Code never saves workspace trust there.
- `usage` prints lines 2-16 of the script's own header comment. Keep that header, the line range and `bin/README.md` in step when changing the CLI.
