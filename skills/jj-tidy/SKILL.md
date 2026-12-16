---
name: jj-tidy
description: Tidy the user's jj stack after pull requests merged. Abandons their changes that already landed on trunk, moves stacks whose parent merged onto trunk, and drops leftover empty changes. Use when the user asks to clean up or tidy their jj stack or log, after a PR merges under a stack, or when `jj log` shows changes from merged work.
---

# jj-tidy

Read the `jj` skill first: its rules (other workspaces, the shared operation log, pushing) hold here too. It touches only
the user's own changes, and everything it does is undone by `jj op undo` until something else runs.

## Why stacks get messy

Squash-merging a PR puts a new commit on trunk; the PR's own changes stay in the user's log, never ancestors of trunk.
When the merged branch is deleted on the remote, `jj git fetch` abandons the local commits only that bookmark kept,
and rebases their descendants onto the old base: work stacked on a merged PR silently loses that PR's changes until
it is rebased onto trunk.

## 1. Look before touching anything

1. `jj workspace list`. Any change that is an ancestor of another workspace's `<name>@` is not yours to rewrite: leave
   it, and say so.
2. If a helper or another session is editing this working copy right now, stop and ask: a rebase changes its files
   under it.
3. `jj git fetch`, then `jj log -r 'trunk()..@'` and the user's other heads:
   `jj log -r 'mine() & mutable() ~ ::trunk()'`.

## 2. Decide, per change, whether it merged

Go from the surest sign to the weakest; stop at the first that answers.

1. Its bookmark has a PR: `gh pr view <bookmark> --json state` (MERGED or not).
2. Its commit was pushed in a PR: `gh pr list --state all --search <commit id> --json number,state`.
3. Trunk has a commit with its subject: `jj log -r '::trunk() & description(substring:"<first line>")'` (a squash
   merge's subject is the PR's title, usually its first change's).
4. Rebased onto trunk, it becomes empty (its content is already there).

A change none of these settles is not merged: keep it. A change whose PR was closed without merging is not yours to
drop either: list it and ask.

## 3. Show, then do

Show the user one line per change: id, subject, and the verdict with its sign (`#436 merged`, `empty on trunk`, `keep:
open PR #440`). Then, unless they object:

1. Abandon the merged changes: `jj abandon '<id> | <id> …'`. A kept change on top of one moves down onto its parent;
   the next step puts it on trunk.
2. Move every kept stack whose root's parent is not on trunk onto trunk: `jj rebase -s <root> -d 'trunk()'`. Check
   `jj log -r 'conflicts() & (trunk()..@)'` after each: a conflict means the merged version on trunk differs from what
   the stack had; resolve it or tell the user, never leave it silently.
3. Abandon empty, undescribed changes that are neither `@` nor any workspace's working copy.
4. Local bookmarks of merged PRs that fetch left behind: `jj bookmark delete <name>` (never on the remote).

## 4. Report

`jj log -r 'trunk()..@'` and the user's other heads as they are now, what was abandoned (with its PR), what was
rebased, and what was kept and why. Say that `jj op undo` restores the previous state.
