### Autopilot-stack

Run the Autopilot-full playbook (`autopilot-full.md`), but do not merge.

1. **In place of step 5, stop at verified.** Stop when each PR is verified and green at its current head, then hand the PRs to the operator, who reviews and lands them. No owner merges, arms auto-merge, or closes. After the handoff, nobody pushes without the operator's go. Every audit tick re-reads this file as well as Autopilot-full, so each tick sees the no-merge rule.
2. **Stack a PR only when it builds on another PR.** This is the one exception to step 3. Base the PR on the other PR's bookmark in place of trunk, per `opening-a-pr.md`. In place of step 2's rebase onto trunk, each PR's changes rebase onto its parent PR's bookmark (`jj rebase -s <child root> -d <parent bookmark>`), and the stack root rebases onto trunk. A new head on the lower PR restacks the PRs above it. A PR whose diff the restack leaves unchanged, per `shipping.md` step 3, keeps its verdict.

**Choosing between the autopilots.** Autopilot-full when the PRs are independent and landing authority is granted. Autopilot-stack when the operator wants review before landing or merge authority is withheld.

**Reply:** catch the operator up per Autopilot-full's reply, listing each PR with its verdict in place of what merged.
