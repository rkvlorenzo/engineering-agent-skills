---
name: plan
description: Turn an engineering request into a specification and implementation plan. Use when asked to plan a change, investigate feasibility before building, or compare approaches to decide what to build.
---

# Plan

Use the target project and the user's request to develop a plan. Keep investigation read-only and limit planning edits to documentation and any metadata required by the project's spec workflow. Begin implementation when the user asks you to proceed.

## Investigate

1. Identify the intended outcome and the user's constraints. Inspect the relevant project instructions, code, configuration, and tests to understand how the change would fit.
2. Use what you can verify in the project. When a decision depends on an external fact, consult a primary source such as official documentation and link to the relevant page. State any assumption that still affects the recommendation.
3. Ask the user only about choices that materially change the plan and cannot be resolved from the evidence. Explain what depends on the answer and recommend an option. Continue planning the parts that can proceed independently.

## Create or update the spec

When planning a concrete change, create or update its spec in the target project before writing the implementation plan. For exploratory work where the intended change is still undecided, report the findings and decisions needed before drafting a spec.

1. Check the target project's instructions, templates, existing specs, and available tools. Look for OpenSpec configuration or artifacts under `openspec/`, and Spec Kit configuration or templates under `.specify/`. A globally installed CLI is an availability signal. Use project files and instructions to determine which workflow the project uses.
2. Follow the project's chosen workflow and reuse any draft for the same change. If both tools are configured, follow the project instructions or the precedent for that area. Ask which to use if both fit and the choice would change where the spec is maintained.
   - **OpenSpec:** Use the project's configured change workflow and schema. Draft the proposed requirements and scenarios as spec deltas in the change's planning artifacts.
   - **Spec Kit:** Use the project's specification workflow and template. Check any hooks before invoking it.
   - For either workflow, use its local templates and spec paths directly when they are clear and a command is unavailable or would make unrelated changes.
3. When neither workflow is usable, follow the project's existing spec location if it has one. Otherwise write `specs/<change-name>/spec.md` using the format below. Reuse a matching spec and preserve unrelated content. If the user requests chat-only work or the workspace is read-only, include the spec in chat and state where it would go.

Keep scope and requirements grounded in the request. Describe observable behavior in the spec and put implementation details in the plan. If a material decision is unresolved, mark it as open and identify the requirements it affects.

Check that the acceptance criteria cover the requirements. Use the project's spec validation command if one is available and fits the planning scope.

### Fallback spec format

```markdown
# <Change title>

## Goal
<Who needs this, what problem it solves, and the intended outcome.>

## Scope
<What the change covers and any explicit exclusions.>

## Requirements
- R1. <Observable behavior or constraint.>

## Acceptance criteria
- <Scenario tied to R1, including the expected result.>

## Open questions
- <Unresolved decision and the requirement it affects, if any.>
```

## Write the plan

Return a Markdown plan in chat and link to the spec or point to its project-relative path. Save a separate plan file when the user asks or the selected workflow calls for one.

- State the outcome in terms the user can verify.
- Recommend an approach and explain tradeoffs when they could change the choice.
- List the implementation steps in dependency order. Name the affected components and prerequisites when known.
- Describe how to verify the result through its normal entry points, including the expected outcome of each relevant check.
- Call out unresolved decisions, material risks, and the steps they affect. Include rollback steps when a change is difficult to reverse.

Match the detail to the work. A small change may need only a few steps and checks. For work that spans components, show how to verify each milestone before proceeding.
