# Refactoring set

Use this set to find worthwhile structural improvements or apply a selected refactor. Read each linked skill before using it.

## Find opportunities

Use [Analyze](../skills/analyze/SKILL.md) to inspect the requested area. Apply the selection criteria in [Refactor](../skills/refactor/SKILL.md) and return a ranked shortlist with the benefit, affected files, and verification needed for each candidate. Stop after reporting the shortlist when the request is a scan.

> Scan this React app for repeated UI that could become shared components. Rank the candidates and explain how each could be verified.

## Apply a refactor

1. Use [Plan](../skills/plan/SKILL.md) when the selected work needs staging or coordination across modules.
2. Use [Refactor](../skills/refactor/SKILL.md) to make the scoped change, compare behavior, and run the full test suite.
3. Use [Code review](../skills/code-review/SKILL.md) to inspect the refactor's local changes for regressions. Report findings and the outcome of verification together.

> Extract the shared card component from the shortlist. Preserve how each caller behaves, run the full suite, and review the result.
