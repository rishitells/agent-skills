---
name: principle-test-behavior-not-implementation
description: "Apply when you write, change, or keep a test. Assert what the code's users can observe, so that the test fails when that behavior breaks and keeps passing when only the internals change."
disable-model-invocation: true
---

# Test Behavior, Not Implementation

A test is a claim about what users of the code can observe through its interface: return values, errors, state they can read back, and effects on outside systems. Private helpers, internal call order, and intermediate data are implementation.

Judge each test against two imagined edits:

- **Break the behavior** (a wrong value, a skipped or doubled effect). If the test still passes, it proves nothing.
- **Change the internals** and keep every observable result. If the test fails, it is pinned to the implementation.

Keep a test that catches the first edit and survives the second. Rewrite or delete the rest.

**Shapes that survive a broken behavior.** A quick check for the first edit: would the test still pass if every function it imports returned `undefined`? These shapes usually do.

- **Weak or no assertion.** No `expect`, or only `toBeDefined`, `toBeTruthy`, `not.toThrow`, `toBeInstanceOf`, `toBeGreaterThan(0)`.
- **Mock or absence only.** Only `toHaveBeenCalled`, `not.toHaveBeenCalled`, `toBeUndefined`, `toEqual([])`, `not.toBe(wrongValue)`.
- **Self-referential.** The expected value comes from the code under test: `expect(f(a)).toBe(f(a))`.
- **Constant pin.** The assertion restates a hand-maintained constant, config default, or prompt string: `expect(LIMITS.maxTools).toBe(8)`.
- **Fixture asserts fixture.** The assertion reads data the test built, and the subject never runs inside the body.

**The fix.** Drive the code through its public interface with a concrete input, and derive the expected value from the requirement: `expect(slugify("Hello, World!")).toBe("hello-world")`. What an external service receives is behavior, so assert the payload it got. A call to an internal helper is not. Pair "this never happens" with a case where it does happen. For a constant, test the mechanism that reads it with one input instead of restating the value. Assert the error type that callers branch on, not the message.

**Keep** a test of a relation across a table's rows (a key present in two tables, a parent that exists), and a compile-time type test.
