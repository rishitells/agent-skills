# Global rules

Rules for every project, loaded from `~/.claude/CLAUDE.md`. This repository is public: rules that name people, projects or
private files stay in that file.

## jj (Jujutsu VCS)

I use jj instead of git. Changes are automatically tracked (no staging area).

- `jj st` - show current change
- `jj log` - show history
- `jj diff` - show changes
- `jj new` - create new change
- `jj describe -m "message"` - set description
- `jj squash` - squash into parent
- `jj git push` - push to remote

A stack should read as if each change had been right the first time. When you revise something an unmerged change
introduced, put the edit into that change, not into a new one on top. A new change is for a new step.

## Workspaces and worktrees

A repo may be checked out as several jj workspaces (or git worktrees) sharing one store. Your workspace is your
cwd; never touch files under another workspace's directory. Other workspaces' working copies show up in `jj log` as
`<workspace-name>@`, often empty or undescribed — never edit, abandon or rebase them.

In jj repos colocated with git, `gh` and read-only git commands (`git diff HEAD`, `git status`) work; use jj for
anything that writes. HEAD is detached there, so `gh pr create` needs `--head <bookmark>` (bookmark from `jj log`).
