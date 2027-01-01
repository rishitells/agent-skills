---
name: ground-rules
description: "Eleven short rules for a good change. Use before planning or implementing any non-trivial code change, and again before calling it done. Also use when writing a spec or judging review findings."
---

# Ground Rules

Read these before you plan, and let them shape the plan. Go through them again before you call the work done. Skip a rule that doesn't apply. For each one that does, say what you checked and what you found; don't just tick it off. Reviewers use the same rules, and also ask what this change could have removed.

**1. Fix the cause, not the symptom.** Trace the problem back to the first place the system went wrong, and fix it there. Ask whether the state that triggered it is legitimate. If it is, handle it. If it should never exist, find what produced it; a guard, retry or fallback would only hide the bug. Then look for the same fault in other places.

**2. Don't break assumptions that other parts rely on.** Don't play whack-a-mole, where fixing one thing breaks another. Before you change something, work out what other code assumes about it: its values, order, timing, errors and defaults. Look beyond direct callers, at stored data, other services and tests. Check that each assumption still holds, or update the part that relies on it in the same change.

**3. Add no more than the problem needs.** Look for something to delete or reuse before you add. Make the smallest change that fully solves the problem, not the smallest diff that hides it. Leave out layers that only pass things on, options nobody uses, and guards for cases that can't happen.

**4. Fit the structure to the problem.** Design as if this requirement had been known from the start, instead of bolting it on. Choose data structures in which invalid combinations can't be expressed. Keep each fact in one place and derive the rest from it, instead of keeping copies in sync. Validate outside data once, where it enters the system, and trust it inside.

**5. Clear out what a better design wouldn't need.** Where you're working, look for code that exists only because the design wasn't thought through from the start: duplicate paths, needless layers, special cases, copies of a fact that must be kept in sync. When you replace something, move its callers and remove the old path. Never remove carelessly. Prove each removal is safe first: find who still uses it, including stored data and other services, know why it was added, and have tests on the behaviour that must stay. Keep the removal as its own step, so it can be reviewed and undone. If the cleanup reaches beyond the area you're changing, write it down and raise it instead of slipping it in.

**6. Leave the whole making sense.** After each change, however small, look at the module around it as if you were reading it for the first time. With this change in place and the removed code never there, would you design it this way? Check that each part has one clear job and sits in the right place, and that APIs haven't gained parameters, options or special cases just to fit this change in. If it no longer holds together, reshape what the change touches, in the same PR. If the right shape reaches further, write it down and raise it.

**7. Keep names true.** Names are part of rule 6, and the easiest part to miss. If the change alters what a type, function or file holds or does, so that its name no longer fits, rename it in the same change, everywhere it is used. Do it only when the new name is right and meaningful. If no good name comes to mind, the part may be doing more than one job, so go back to rule 6.

**8. Plan for repeats, concurrency and interruption.** Ask what happens if the operation runs twice, if something else changes the same state at the same time, and if it stops halfway. Running it again should lead to the same correct end state. First ask whether the state needs to be shared at all. If it does, enforce safe access in code, such as with a lock, a transaction or a single owner, not by convention.

**9. Decide how you will prove it, then see it work.** Choose the check before you write the code. Then use the changed behaviour for real and look at the actual result; a passing build or somebody's report is not proof. Each test should fail when the behaviour breaks, and keep passing when only the internals change. Say plainly what you did not check.

**10. Ask whether a proven finding is a real problem.** A proof can hold up mechanically and still not show a real bug: it shows that something can happen, not that it matters. Before you act on a finding, ask whether it can happen in real use, who it would affect, and whether it breaks what was intended. If you dismiss it, say why.

**11. Put each edit in the jj change it belongs to.** A stack should read as if each jj change had been right the first time. When you revise something an unmerged jj change introduced, such as after a review, a rename or a bug you found, put the edit into that change with `jj squash --into <change>`, not into a new one on top. A new jj change is for a new step, one that makes sense and can be checked on its own. Once a jj change is merged, or others have built on it, leave it alone and put the fix in a new one.
