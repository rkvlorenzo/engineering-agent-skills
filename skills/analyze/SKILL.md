---
name: analyze
description: Investigate an engineering question and report evidence-backed findings. Use to explain behavior, diagnose a problem, evaluate code for improvements or optimizations, or check consistency across specs, plans, tasks, implementation, and tests.
---

# Analyze

Keep the investigation read-only. Return findings in Markdown in chat by default. Make code changes when the user asks you to proceed.

## Investigate

1. Identify the question, target area, and expected behavior. Check the project instructions and read the artifacts relevant to the request. If the scope is ambiguous, make a reasonable assumption or ask when the choice would materially change the findings.
2. For a behavior or failure, trace the relevant path from its entry point to the outcome. Use available code, configuration, tests, logs, or other evidence to check each plausible explanation. Distinguish observed behavior from what the code suggests.
3. For an artifact consistency check, identify the active spec and its corresponding plan and tasks. Use the project's OpenSpec, Spec Kit, or local artifacts as available. Map each relevant requirement to its acceptance criteria, planned work, and any existing implementation or test evidence. Look for contradictions, ambiguous requirements, and gaps in planned work or verification. Judge gaps against the project's current stage and the purpose of each artifact.

## Evaluate improvements

1. Read the target code, relevant callers, and tests to understand the behavior that changes should preserve. For a general improvement request, consider correctness, readability, maintainability, and performance. For an optimization request, focus on the cost that matters to the user.
2. Tie each optimization to a concrete cost, such as repeated work, allocations, I/O, or time and space complexity. Use available evidence about input sizes, call frequency, or benchmarks. State whether the benefit is measured or expected. When it depends on the workload, describe what to measure on representative inputs and what result would justify the change.
3. Recommend the highest-value changes first. For each, explain why it helps, what it costs, any behavior or edge cases it must preserve, and how to verify it. Use a small illustrative snippet when it makes the recommendation clearer.

## Report

- Lead with the answer or the most important finding.
- Order findings by impact. For each, describe the evidence with project-relative file and line references or section names, and explain the consequence.
- Mark unverified explanations as hypotheses. If evidence is missing, name what would confirm the conclusion.
- When comparing several requirements, use a compact table showing each requirement, its coverage, and any gap.
