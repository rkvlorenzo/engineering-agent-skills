---
name: refactor
description: Find or apply behavior-preserving improvements to code structure. Use to remove meaningful duplication, extract a reusable component or helper, name a shared constant, or simplify existing code.
---

# Refactor

Improve the structure of existing code while preserving its observable behavior and caller contracts.

## Choose an approach

1. Preserve the existing contract, including outputs, errors, and side effects. Respect the language and framework rules that affect correctness for the versions the project uses.
2. Follow project instructions and tooling, then look at nearby code and tests for established patterns. Reuse a local abstraction when it serves the same purpose. Choose placement and naming that fit the area being changed.
3. Consult version-appropriate official guidance when the project leaves a meaningful decision open or a local pattern may conflict with a language or framework rule. Use that guidance to inform the smallest suitable change. For example, check [React's state preservation rules](https://react.dev/learn/preserving-and-resetting-state) when moving stateful UI or [PEP 8's constant naming guidance](https://peps.python.org/pep-0008/#constants) when the Python project has no convention.

If a local pattern conflicts with a rule that affects correctness, explain the conflict and continue with any scoped work that preserves behavior. Get the user's decision before changing behavior, a public interface, or a project-wide convention.

## Find opportunities

Read the project instructions, relevant code, callers, and tests. For a broad scan, keep the work read-only and return a ranked shortlist. For each candidate, name the affected files, explain the benefit and tradeoffs, and describe how to verify it. A request to refactor a specific area or apply a selected candidate authorizes edits within that scope.

Look for repeated code that serves the same purpose, deeply nested logic, and functions or modules with responsibilities that can be separated cleanly. Prefer the simplest change that improves clarity.

- **React:** Extract a shared component when repeated UI has the same role and interactions and fits a clear prop interface. Check rendering, state ownership, event handling, and accessibility.
- **Python:** Name a constant when repeated values express the same rule. Extract a helper when callers share the same operation and assumptions. Check return values, exceptions, and side effects.
- **Across languages:** Consider clarifying names, simplifying branches, or splitting a function along a coherent responsibility. Leave coincidental duplication in place when sharing it would couple unrelated behavior.

## Apply the refactor

1. Identify the behavior to preserve, including outputs, error cases, and side effects that callers depend on. Establish a baseline with the existing tests and representative inputs. Run the full test suite before editing when feasible and record known failures.
2. Make the smallest cohesive change. Update the affected callers and preserve unrelated workspace edits.
3. Keep test expectations for existing behavior intact. Update test wiring when a structural change requires it, and add coverage for behavior at risk if the existing suite misses it.

## Verify and report

Compare the before and after results through normal entry points, including relevant edge cases. Run focused checks and the project's full test suite after editing. Investigate regressions and fix those caused by the refactor.

Call the refactor verified only after the behavior checks and full suite pass. If any checks fail, are unavailable, or cannot run, report what happened, which failures were present at baseline if known, and what remains to verify. Summarize the structural improvements and the commands and results that support the outcome.
