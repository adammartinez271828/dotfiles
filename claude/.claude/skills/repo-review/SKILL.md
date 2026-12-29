---
name: repo-review
description: Structural review of the repo in the current directory so that future agents get crisp, accurate context. Audits CLAUDE.md and other agent context files against a written standard, plus repo hygiene, doc sprawl, the dev loop and code layout. Makes small fixes in session and writes larger work up as a plan. Use when the user asks to review, audit or tidy a repo's structure, its CLAUDE.md, or its readiness for agents. Not a code review and not a bug hunt.
argument-hint: "[optional focus or limit, e.g. 'claude files only' or 'report only']"
---

# Repo review

Review the repository in the current working directory for structure. The goal is that the next agent to work here, often a Sonnet-class model starting cold, finds accurate context quickly and is not misled by stale or missing documentation. This is a structural review: do not read the code for bugs, and do not review style line by line.

If the user gave a focus or a limit, it is here and takes precedence over the defaults below: $ARGUMENTS

Before starting, read [lessons.md](lessons.md) in this skill's directory. It holds lessons from earlier reviews that have not yet been folded into this file; treat them as part of these instructions.

Work through the steps in order. Finish in one session without checking in, except where a step says to ask.

## 1. Classify the folder

What you may change depends on whose project this is, so settle that first. Look at `git remote -v`, the commit authors against `git config user.email`, and the license and README.

- **The user's own git repo.** Full review, as described below.
- **Someone else's project** (an upstream clone, or a fork that tracks one). Change nothing tracked, create no branch and open no PR. Review how well an agent could work in it and put the findings in your reply. If local notes would help, propose the text of a `CLAUDE.local.md` in the reply and let the user decide.
- **A folder that is not a git repo.** A change to an existing file here cannot be undone, so do not modify, move or delete anything. Do the full audit and write the result as a new file, `structure-review-<YYYY-MM-DD>.md` at the top of the folder; creating a file is safe because deleting it undoes it. Use the plan format from step 6, and include the fixes you would have made in session as the first items, each with the exact edit. Then summarise in your reply and ask whether the user wants `git init`. If they agree, initialise it, commit the folder as it stands, and continue as a local-only repo.
- **Not a project** (backups, an empty folder, loose logs). Say so in one or two lines and stop.

If ownership is unclear, for example a fork carrying many of the user's commits, ask before editing.

## 2. Set up git

- Run `git status` before anything else. Changes that were already there belong to the user: do not stage, stash, revert or reformat them. If a file you want to edit already has uncommitted changes, leave it alone and report the fix you would have made.
- **Repo with a remote:** create a branch `repo-review/<YYYY-MM-DD>` (take the date from `date +%F`) from the current HEAD, commit there, push the branch, and open a PR with `gh pr create`. Do not merge it.
- **Local-only repo:** commit on the current branch.
- **Live checkout** (files outside the repo link into it, or a service runs from it): switching branch or editing in place is already a deployment, so do the work in a `git worktree` outside the repo and leave the user's checkout on its own branch. Remove the worktree after pushing. Confirm that each check you document also works from a worktree.
- Before using a worktree, check whether the repo's hooks or checks read gitignored files, such as a block list of private values. Those files are absent in a worktree, and a check may get weaker without failing. Make them available there first. If you cannot, work in the main checkout when it is not live, and switch back to the user's branch after pushing; when it is live, ask the user how to proceed.
- Make one commit per kind of change (for example: gitignore, CLAUDE.md corrections, CLAUDE.md restructure, each code fix), so the user can revert one without losing the others.
- Check whether the remote is public (`gh repo view --json visibility`). If it is, everything you commit and everything in the PR text is published. Follow the repo's own rules on private information, and keep personal details, hostnames and local paths out of commits, the plan file and the PR text.
- Do not bypass hooks (`--no-verify`) and do not rewrite history. If a hook rejects a commit, fix the cause or report it.

## 3. Read the repo

Read enough to judge structure, not everything:

- every `CLAUDE.md`, `CLAUDE.local.md` and `AGENTS.md`, and everything under `.claude/` (rules, skills, commands, agents, settings)
- the README, the list of files under `docs/`, and any root-level notes such as `PLAN.md`, `HANDOFF.md`, `LOG.md`, `TODO`
- the directory tree two or three levels deep, the manifests (`pyproject.toml`, `package.json`, `Makefile`, and so on), CI config, git hooks and `.gitignore`
- `git log --oneline -30` and the list of tracked files, for how the repo is really used
- source files only as far as needed to check a documented claim or to judge layout

The audit is static. Do not run the project's commands to see whether they work. Instead confirm that each thing the docs name exists: the path is there, the make target is in the Makefile, the script is in the manifest, the CLI subcommand is in the source.

## 4. The standard for agent context files

Judge the files against these points. Each has a reason; where the reason does not apply to this repo, use judgment and say so in the report.

1. **The root `CLAUDE.md` is under about 200 lines and about 10 KB.** It loads into every session, and longer files are followed less reliably. Over either limit it is oversized: a few very long paragraphs cost as much as many short lines.
2. **It holds what an agent needs in every session and cannot work out from the repo itself:** a short paragraph on what the repo is and is not; the exact commands that check a change; conventions and invariants that are not obvious; facts that were established the hard way and must not be "fixed"; things never to do here, each with its reason; and pointers to deeper material. Leave out descriptions of architecture and file layout that an agent would see by listing the tree. Keep layout notes only where they record a convention, such as where a new file of a given kind belongs.
3. **It describes the present.** History and incident narratives go to a log, a changelog or git. Work in flight goes to a plan file. A handoff note for work that has finished is deleted or archived, after any lasting fact in it has been moved to where it belongs.
4. **Depth is loaded on demand.** Knowledge about one area goes in a `CLAUDE.md` in that subdirectory (loaded when an agent touches files there) or in `.claude/rules/*.md` with `paths:` frontmatter. A multi-step procedure becomes a skill under `.claude/skills/`. Reference material goes under `docs/` and is linked from the root file by plain path with a cue for when to read it, for example "Read `docs/backup.md` before changing the backup scripts." Do not use `@path` imports for this: an import loads at launch with the file that names it, so it saves nothing. Where a tool copies, links or packages whole directories, check that a `CLAUDE.md` inside one would not be shipped with it; if it would, use `.claude/rules/*.md` with `paths:`, or the root file.
5. **Rules are stated plainly, with the reason.** No capitals or "IMPORTANT" for emphasis; current models follow a plain line and tend to over-apply an emphasised one. A rule that allows no exception and matters enough to enforce belongs in a hook or a permission deny rule: put that in the plan and keep the prose line until it exists.
6. **Everything named exists.** Each path, command, make target, script and skill that the files mention is real and spelled as written. Fix the stale ones, or remove them.
7. **A Sonnet-class reader can act on it without guessing.** Commands are written out in full. Each thing has one name, used throughout. Project terms are defined where first used. No sentence depends on context the reader lacks, such as "as discussed" or "the usual way". Instructions that conflict are resolved, not left side by side.
8. **Each fact lives in one place.** The README is for people and `CLAUDE.md` for agents; where they overlap, one points to the other. If the repo has an `AGENTS.md` for other tools, `CLAUDE.md` contains `@AGENTS.md` and adds only what is specific to Claude.
9. **Settings are in the right file.** Permissions worth sharing are in a committed `.claude/settings.json`. `.claude/settings.local.json` and `CLAUDE.local.md` are gitignored. Paths and values specific to one machine live in `CLAUDE.local.md`, unless the repo is about that one machine.
10. **A repo with no `CLAUDE.md`** gets one written to this standard, if it has enough substance for an agent to work in.

If something here conflicts with how Claude Code behaves today, check https://code.claude.com/docs/en/memory. The docs win; tell the user about the difference so this skill can be updated.

## 5. Other structural checks

- **Hygiene.** Build output, logs, caches or editor files that are tracked. A missing or thin `.gitignore`. Stray files at the root. Anything that looks like a secret or personal data, which matters most in a public repo.
- **Doc sprawl.** Several files covering the same ground, dead links, docs for things that were removed, notes nothing links to.
- **Dev loop.** Whether there is one obvious way to check a change (tests, lint, type check, a validation script, a pre-commit hook), and whether `CLAUDE.md` names it exactly. A repo with nothing to run, such as notes or config, should say that in a line so an agent does not go looking.
- **Code layout.** Directory structure that hides where things belong, very large files that mix concerns, duplicated or dead modules, names that mislead. Record these for the plan; do not restructure code in this session.

## 6. Fix now, or plan

**Fix in this session:**

- Corrections and restructuring of agent context files and docs. Splitting an oversized `CLAUDE.md` is in scope and gets its own commit. Treat it as a move with nothing lost: every fact removed from the file either lands somewhere named, or is listed in the commit message as dropped, with the reason. Hard-won domain knowledge is the most valuable content in these files, so move it; do not trim it.
- Hygiene: `.gitignore` entries, and untracking generated files with `git rm --cached` so that the copy on disk stays.
- Small code or config fixes: a few lines, an obvious cause, and no change to intended behaviour (a wrong path, a dead reference, a broken script name). After such a fix, run the repo's own documented check for it, provided that check is local and has no side effects. If there is no safe check, move the fix to the plan.

**Put in the plan:** anything that restructures code, changes behaviour, touches many files, needs a decision from the user, or cannot be verified safely.

**Leave alone, whatever the docs suggest:** do not run anything that deploys, installs, writes outside the repo, or touches hardware, the host system or a network service. Do not delete untracked files. If you find a secret, do not repeat its value anywhere; report the file and line, and put rotation and history cleanup in the plan.

**The plan file** goes where the repo already keeps plans, or else at `docs/plans/structure-review-<YYYY-MM-DD>.md`, and is committed with the rest. Write it so that an agent with no memory of this session can carry out one item at a time. Each item has: the problem; the evidence, as paths; the proposed change; ordered steps; how to verify it; the risk; and a rough size. Order the items by value. Leave the plan out if there is nothing for it.

## 7. Cold-read test

After the fixes, check the result with a reader who knows nothing. Spawn one subagent on the Sonnet model. Give it only the repo path, tell it to change nothing, and ask it to answer from what it finds, naming the file behind each answer:

1. What is this repo, and what is it not?
2. You have made a change. What exactly do you run or check before calling it done?
3. One question specific to this repo, about where a realistic new piece of work would go. Write it yourself.
4. What must you never do here, and why?
5. What was unclear or contradictory, and where did you have to guess?

Compare its answers with what you know. A wrong answer, or a right one that took guessing, is a gap in the docs: fix it if it is a doc fix, otherwise add it to the plan. Rerun the test once if the fixes were substantial, and not more than that. Skip the test for a folder you were not allowed to edit.

## 8. Report

Reply briefly, in this order:

- how you classified the folder
- what you changed, one line per commit, and the PR link if there is one
- the plan file path and the titles of its items
- what the cold-read test showed, including gaps that remain
- anything that needs the user's decision
- what you did not verify, for example that the documented commands were checked for existence and not executed
- any lesson you recorded for this skill (step 9)

## 9. Feed lessons back into this skill

Each review is also a test of these instructions. Before finishing, ask whether this run showed that the skill itself should change: a point of the standard that was wrong or did not fit a kind of repo, a check that was missing, a step that was unclear or made you guess, a fix that the rules sent to the wrong side of the fix-or-plan line, or a kind of gap that the cold-read test exposed and the standard does not cover.

Record a lesson only if it would change what a future review does in a different repo. A fact about this repo belongs in this repo's own files. Most runs will have nothing to add, and that is the expected result; do not write an entry for the sake of having one.

Append each lesson to `lessons.md` in this skill's directory, and do not edit `SKILL.md` itself: several reviews may run at once, and an append-only file keeps them from colliding while the user decides what becomes permanent. An entry has this form:

```
## <YYYY-MM-DD> <short title>
- Seen: what happened, described by the kind of repo ("a notes-only repo", "a Python CLI with uv"), not by its name.
- Change: the instruction to add, alter or remove, worded as it should read in the skill.
- Why: the reason, in a sentence.
```

The skill's directory is tracked in a repo that may be public, so keep repo names, paths, hostnames and personal details out of entries. Do not commit the change there; the user reviews it. If an existing entry already covers the lesson, add a line to it saying it was seen again, since repetition is the signal that it should move into `SKILL.md`. If `lessons.md` has grown past about ten entries, say so in the report so the user can have them folded in.
