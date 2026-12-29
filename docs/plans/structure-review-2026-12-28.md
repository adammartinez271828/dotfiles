# Structure review, 2026-12-28

Follow-up work from a structural review. Items are independent and ordered by value. Read `CLAUDE.md` first; in particular, do not run `./install.sh` without `-n`, or `stow` without `--simulate`, against the real home directory. Delete this file when its items are done or rejected.

## 1. Make install.sh refuse to run on a dirty tree

- **Problem:** `install.sh` runs `stow --adopt`, then tells the user to restore the repo with `git checkout -- .`. If the tree already had uncommitted edits, that command discards them along with the adopted files, and adoption may already have overwritten an edited file. The "stow --adopt pulled pre-existing host files" note also appears whenever anything at all is uncommitted, including an untracked file that has nothing to do with adoption.
- **Evidence:** `install.sh`, step 3 (`stow --adopt` and the `git status --porcelain` test after it); `README.md`, "Install".
- **Change:** before step 1 of a real run, exit with a message if tracked files have uncommitted changes. After stowing, test tracked changes only, so the note means what it says.
- **Steps:**
  1. After the check that stow is installed, add: if `dry_run` is 0 and `git status --porcelain --untracked-files=no` prints anything, print "commit or stash your changes first" to stderr and exit 1.
  2. In the test after `stow --adopt`, add `--untracked-files=no` to `git status --porcelain`.
  3. Add a sentence on the new check to the "Install" section of `README.md`, and update the `--adopt` bullet in `CLAUDE.md`.
- **Verify:** `shellcheck install.sh` passes and `./install.sh -n` still works on a dirty tree. For the real path, clone the repo into a temporary directory, create an empty temporary home, edit a tracked file in the clone, and run `HOME=<temporary home> ./install.sh` there: it must exit 1 with that home still empty.
- **Risk:** low. It changes behaviour: a re-run with local edits now stops instead of continuing.
- **Size:** about 10 lines.

## 2. Enforce the no-deploy rule with permissions

- **Problem:** "do not run install.sh or stow against the home directory" allows no exception for an agent, but only prose enforces it.
- **Evidence:** `CLAUDE.md`, "This checkout is live"; the repo has no `.claude/settings.json` of its own.
- **Change:** add a project-level `.claude/settings.json` at the repo root with deny rules for `stow` without `--simulate` and for `install.sh` without `-n`. This is a different file from the untracked `~/.claude/settings.json`, and it is outside the `claude/` package, so stow never links it.
- **Steps:**
  1. Confirm with the user that they want this: it also blocks an agent they explicitly ask to deploy.
  2. Read https://code.claude.com/docs/en/permissions for the current rule syntax. Deny rules win over allow rules, so the patterns must not match `./install.sh -n` or `stow --simulate`. If the syntax cannot express that, use a PreToolUse hook instead.
  3. Write the file and mention it in `CLAUDE.md` beside the prose rule. In `README.md`, "Layout", add `.claude/` to the exception for `docs/`.
- **Verify:** in a new session, `./install.sh -n` and `stow --simulate` are allowed. For the deny side, ask for `stow --target=<empty temporary directory> tmux`, which is harmless if the rule fails.
- **Risk:** low. Pattern rules can be sidestepped by other spellings of a command, so keep the prose rule.
- **Size:** one small file.
