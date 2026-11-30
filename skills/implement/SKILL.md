---
name: implement
description: Build and verify a change from a concrete request or an approved spec or plan. Use when asked to implement a feature, fix a bug, apply an agreed improvement, or build a defined project.
---

# Implement

Deliver a working local change. Start from the user's request and use any applicable spec, plan, and task list in the target project.

## Establish scope

1. Read the project instructions and inspect the relevant code, tests, and existing workspace changes. Identify the requested outcome and how to verify it.
2. If the request refers to an OpenSpec change, Spec Kit feature, or local plan, locate the matching artifacts and use their requirements, acceptance criteria, and task order. A concrete request is enough to start when it gives you a clear outcome and scope.
3. Resolve routine choices using project conventions. Ask about unresolved requirements or conflicts only when the answer would materially change the result. Continue work that can proceed independently.

## Build the change

- Reuse existing project code and tools where they fit. For a new project, choose the smallest setup that supports the requested outcome.
- Work in dependency order. Keep edits within scope, preserve unrelated workspace changes, and maintain existing behavior outside the requested change. Update an existing task list to reflect work actually completed.
- Keep the result local by default. Create commits, push, open pull requests, or deploy when the user explicitly requests those actions.

## Use test-first development where it fits

- For new or corrected behavior with a suitable test setup, take one case from the QA cases, spec, or request. Write a runnable test for the expected behavior and confirm it fails for the intended reason. Make the smallest change that passes it, rerun the relevant tests, and refactor if it helps. Repeat for the next case.
- For behavior-preserving changes, run the relevant existing tests and add coverage when important behavior would otherwise go unchecked. For changes better verified by inspection or a manual check, record the check and its expected result.

## Verify and hand off

1. Exercise the changed behavior through its normal entry points and check it against the acceptance criteria. Start with focused checks, then run broader tests, builds, or lint checks when relevant. Add or update tests when requested, required by the project, or needed to catch a regression.
2. Inspect the final changes for missing requirements and unintended edits. Investigate check failures and fix those caused by the change. Record any checks you could not run and why.
3. Summarize what changed, the verification results, and any material assumptions or remaining issues. Include file references when they help the user find the changes.
