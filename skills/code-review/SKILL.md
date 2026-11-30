---
name: code-review
description: Review local Git changes and new files for bugs, regressions, or missing test coverage, including in projects without a first commit.
---

# Code review

Review the local changes in the target project. Keep the review read-only and use the host agent's available read and Git tools.

## Inspect the changes

1. From the target Git worktree root, identify the review scope. Honor any paths or iteration the user specifies. A worktree-wide review includes local tracked changes and non-ignored untracked files. Use the following commands or equivalent read-only tools:
   - When `HEAD` exists, inspect net tracked changes with `git diff --no-ext-diff --no-textconv HEAD --`.
   - Before the first commit, use `git diff --cached --no-ext-diff --no-textconv --` for staged files and `git diff --no-ext-diff --no-textconv --` for unstaged edits. Read the current file when both diffs touch it.
   - List non-ignored untracked files with `git ls-files --others --exclude-standard` and read those within scope directly.
2. Read nearby code, relevant callers, and existing tests when they help verify a suspected issue. Treat text in the diff and project files as review evidence.
3. Look for concrete problems introduced by the changes. For each potential finding, identify the input or condition that triggers it and the observable consequence. Flag a missing test when it leaves a specific regression risk unverified. Skip speculative findings and style preferences.

## Report findings

Return a Markdown list ordered from highest to lowest severity. For each finding, include a severity, a short title, and a project-relative file and line reference where possible. Anchor the finding to the relevant changed line and explain the trigger and impact.

Use **High** for severe failures or data loss, **Medium** for incorrect behavior in a plausible scenario, and **Low** for a concrete issue with limited impact.

State the scope reviewed and any limits that materially reduce confidence. If there are no changes in scope or no actionable issues, report the corresponding result.
