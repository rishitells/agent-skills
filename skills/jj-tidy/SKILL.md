---
name: jj-tidy
description: Clean up merged work and stranded stacks in jj. Use when tidying a jj log or stack, after a PR merges under a stack, or when `jj log` still shows merged work.
---

# jj-tidy

Run `jj git fetch`, then audit all changes in `'mine() & mutable() ~ ::trunk()'` (not just `trunk()..@`).

## Detect merged changes

Stop at the first signal that answers:

1. PR state for its bookmark (`gh pr view <bookmark>`)
2. PR containing its commit ID (`gh pr list --state all --search <id>`, using the pushed ID from `jj evolog` if `fetch` rebased it)
3. Matching subject with `(#<pr>)` on `trunk()`
4. Rebasing onto `trunk()` makes it empty

If uncertain, keep it.

## Plan, then clean up

Show a one-line plan per change (ID, subject, action, reason) and note the current `jj op` ID as a restore point.

Ask before proceeding if a rewrite would move a non-empty `@`, drop a closed-without-merge PR, or if it's unclear whether a stack's parent merged.

Otherwise:
- Abandon merged changes and leftover empty, undescribed changes (never any workspace's working copy).
- Rebase kept stacks onto `trunk()` only if a parent beneath them merged (abandoned now, in this fetch's output, or by an earlier fetch in `jj op log`) or their base isn't in `::trunk()`. Leave stacks based on an older `trunk()` commit alone unless asked.
- Delete local bookmarks for merged PRs (never remote ones).
- Report any conflicts and summarize the final log.
