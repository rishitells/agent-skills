---
name: jj-tidy
description: Tidy the user's jj stack after pull requests merged. Abandons their changes that already landed on trunk, moves stacks whose parent merged onto trunk, and drops leftover empty changes. Use when the user asks to clean up or tidy their jj stack or log, after a PR merges under a stack, or when `jj log` shows changes from merged work.
---

# jj-tidy

Changes in scope: `'mine() & mutable() ~ ::trunk()'`, not only `trunk()..@`.

**Why stacks get messy.** A squash merge puts a new commit on trunk, so the PR's own changes are never ancestors of
trunk: ancestry can't tell you what merged. When the merged branch is deleted on the remote, `jj git fetch` abandons
the changes only that bookmark kept and rebases what was stacked on them onto the old base. That work silently loses
the merged PR's changes until it is rebased onto trunk.

**Merged or not**, per change, surest sign first; stop at the first that answers:

1. its bookmark's PR state (`gh pr view <bookmark>`);
2. a PR that contains its commit id (`gh pr list --state all --search <commit id>`; use the pushed id from
   `jj evolog` if fetch rebased it);
3. a commit on trunk with its subject, whose `(#<pr>)` names the PR;
4. it becomes empty when rebased onto trunk.

Nothing settles it: keep it. Its PR was closed without merging: ask before dropping it.

**Show, then do.** Fetch, then give one line per change: id, subject, verdict and its sign (`#436 merged`, `keep: open
PR #440`). Note the operation id before the first rewrite and report it as the restore point (`jj op restore <id>`,
under the `jj` skill's shared-log rule). Unless the user objects:

- abandon the merged changes;
- rebase a kept stack onto trunk when a change beneath it merged (abandoned by you, or by fetch: its output or
  `jj op log` shows it), or when its base is not in `::trunk()`. A stack that only started from an older trunk commit
  stays put unless the user asks; if you can't tell which, ask;
- if an abandon or rebase would move a non-empty `@`, put that in the verdict list and wait for a yes: the work is
  kept, but its files on disk change;
- never leave a conflict unreported;
- abandon empty, undescribed changes that are no workspace's working copy;
- delete local bookmarks of merged PRs, never remote ones.

End with the log as it now is: what was abandoned (with its PR), rebased, and kept, and why.
