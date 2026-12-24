---
name: ground-rules
description: "Nine short rules for a good change. Use before planning or implementing any non-trivial code change, and again before calling it done. Also use when writing a spec or judging review findings."
---

# Ground Rules

Read these before you plan, and let them shape the plan. Go through them again before you call the work done. Skip a rule that doesn't apply. For one that does, point to evidence, not a tick. Reviewers use the same rules, and also ask what this change could have removed.

**1. Fix the cause.** Find the first place things went wrong and make the change there, not where the problem showed. A guard, retry or fallback is right only when the state it handles is legitimate. Look for the same fault elsewhere.

**2. Find what relies on it before you change it.** Don't play whack-a-mole, where fixing one thing breaks another. Name what will be different for others: values, order, timing, errors, defaults. Find the callers, stored data and tests that assume the old way, and check each one.

**3. Keep it simple.** Look for something to delete before you add. Leave out wrappers with one caller and options nobody uses.

**4. Fit the structure to the problem.** Shape the code as if this requirement had been there from the start. Make states that can't happen impossible to write, keep each fact in one place, and check outside data once, where it enters.

**5. Clear out what a better design wouldn't need.** Where you're working, look for code that exists only because the design grew piece by piece: duplicate paths, layers that only pass things on, special cases, syncing between two copies of a fact. Once the callers have moved to a new path, remove the old one. Prove each removal is safe first: find who still uses it, including stored data and other services, know why it was added, and have tests on the behaviour that must stay. Keep the removal as its own step, so it can be reviewed and undone. If it reaches beyond your change, write it down and raise it instead.

**6. Keep names true.** If the change alters what a type, function or file holds or does, rename it in the same change. Rename only when the new name is right and says more than the old one.

**7. Plan for twice, together and halfway.** Ask what happens if it runs twice, runs at the same time as something else, or stops in the middle. The end result should be the same. Avoid shared state; where it must be shared, enforce the order in code, not by convention.

**8. Decide how you will prove it, then see it work.** Choose the check before you write the code. Run the real thing, not only the build. A test should fail when the behaviour breaks and survive a change to the internals. Say what you did not check.

**9. Ask whether a finding is a real problem.** A proof shows that something can happen, not that it matters. Before you act on a finding, ask who would hit it and whether it breaks what was intended.
