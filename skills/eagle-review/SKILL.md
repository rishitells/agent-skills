---
name: eagle-review
description: "Apply when reviewing a spec, RFC, large PR, stacked changes, or high-blast-radius refactor. Partitions the target across parallel read-only adversarial subagents by risk boundary, demands proof by file:line and trace, spot-verifies top claims against the live tree, and reuses the same auditors across re-review rounds."
disable-model-invocation: true
---

# Eagle Review

A single reviewer reading a large diff or spec dilutes attention. Split the target into disjoint risk boundaries, audit them in parallel with read-only adversarial subagents, and report only what you can prove against the live tree.

**Posture:** Read-only. Never edit files. The deliverable is verified proof, not patches or style opinions. Load [Engineering Principles](../engineering-principles/SKILL.md) alongside this review; read the full leaf `SKILL.md` for any principle whose trigger matches a finding, and cite only principles whose leaf was read and that actually sharpened or changed a finding.

## Method

1. **Scope first.** Measure the real surface before spawning auditors (changed files, commit range, target docs, and whether uncommitted working-copy edits exist).
2. **Partition by risk boundary, not by file count.** Spawn 3–6 parallel read-only subagents with zero overlap and 100% coverage of the surface:

| Target | Default risk boundaries |
|---|---|
| **Spec / RFC / Design** | (1) Data model, storage, transactions & lock ordering · (2) Core domain / state-machine algebra & edge cases · (3) External APIs, permissions, lag & failure modes · (4) Callers, UI / clients, flags & ops · (5) Contradictions with existing decisions/docs & stranger-read clarity |
| **Code / PR / Stack** | (1) Storage, migrations & schema · (2) Core logic, state & concurrency · (3) Auth, boundaries, input validation & SSRF/XSS · (4) UI, lifecycle, streaming & a11y · (5) Config, build, deploy & test blind spots |
| **Regression sweep** | Partition by subsystem; hunt runtime invariants (render loops, stale closures, cleanup/abort leaks, identity changes, uncompiled-test blind spots). |

3. **Demand proof, drop speculation.** Instruct every subagent:
   - Cite exact `file:line` and trace the concrete execution path (`input → state → failure`).
   - Verify every claim against the actual code or spec; never infer from names or comments.
   - Flag structural violations (shared mutable state, root-cause workarounds, leaky boundaries, unverified proxies) when they cause concrete risk, not as abstract slogans.
   - Report zero style nits and zero hypotheticals. If it cannot be traced to a failure, omit it.
4. **Spot-verify before reporting.** Subagent output is a lead, not truth. Before replying, read the live files for every `BLOCKER` and top `HIGH` finding to rule out stale diffs, already-fixed working-copy lines, and false positives, per [Prove It Works](../principle-prove-it-works/SKILL.md).
5. **Reuse the same auditors on re-review.** When asked to check again after fixes, message the *existing* subagents instead of spawning fresh ones. Each marks its prior findings `FIXED`, `PARTIALLY FIXED`, or `STILL OPEN` and hunts specifically for **new bugs introduced by the fixes**.

## Output Contract

- **Deduplicate and rank strictly:** `BLOCKER` (data loss/corruption, security/auth hole, deadlock, broken contract, crash) → `HIGH` (real behavioral bug, race, missing core path) → `MEDIUM` (real edge case) → `LOW` (minor gap).
- **Separate concerns:** Keep blocking issues distinct from build-time implementation notes and upstream/out-of-scope quirks.
- **Show what passed:** Include a brief verified-clean summary so the human knows which high-risk areas were actually checked and held up.
- **Link everything:** Use clickable `file://` links with line numbers.

## Boundaries

**When it applies:** Specs and RFCs before agreeing; multi-file PRs or stacked changes; pre-merge regression sweeps; security- or concurrency-sensitive changes.

**When it doesn't:** Small 1–2 file fixes, typo/copy edits, or quick factual lookups—review those directly without spawning subagents.
