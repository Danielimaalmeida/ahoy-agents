---
name: resolve-conflicts
description: Resolve the merge conflicts between a branch and its base branch, keeping what both sides changed. Use when a task or a rework note says a pull request or a branch conflicts with its base.
---

# Resolve merge conflicts

The goal is a branch that does what both sides meant. Your task names the branch to merge, what you may not do with git
and how to report; this skill says how to resolve.

## 1. Understand both sides first

For each conflicting file, read what the branch changed and what the base changed since they parted, before you edit:

```bash
git diff --name-only --diff-filter=U   # the files in conflict
git log --merge --oneline -- <file>    # the commits of both sides that touch it
git diff --base -- <file>              # against the version both sides started from
```

## 2. Resolve each file

- Keep both changes. Never take one whole side of a file (`--ours`, `--theirs`) only to make the conflict go away.
- When both sides changed the same behaviour, keep the base's new shape and fit the branch's change into it.
- A lockfile is never edited by hand: resolve its manifest first (`package.json`, for example), then regenerate the
  lockfile with the package manager.
- Change only what the merge needs. A fix or a clean-up is not part of a merge.

## 3. Stop where the choice is about the product

When the two sides want different behaviour and only one can stay, do not pick one. Report the conflict, with what each
side wants, the way your task says.

## 4. Check before you commit

- `git diff --check` finds no conflict markers left.
- The build and the tests pass. Git does not see every conflict: code that merged cleanly may still call something the
  other side renamed or removed.
- Commit the merge as a merge commit.
