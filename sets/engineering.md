# Engineering set

Use this set in the target project. Choose the skills that match the user's request and read their linked instructions before applying them.

| Skill | Use when |
| --- | --- |
| [Plan](../skills/plan/SKILL.md) | The user wants to define a change, write a spec, or decide how to build it. |
| [Analyze](../skills/analyze/SKILL.md) | The user wants to understand behavior, investigate a problem, evaluate an improvement, or check a plan for gaps. |
| [QA](../skills/qa/SKILL.md) | A behavior change needs test cases or an acceptance check. |
| [Implement](../skills/implement/SKILL.md) | The user asks you to make a concrete change or carry out a plan. |
| [Code review](../skills/code-review/SKILL.md) | The user wants findings on local changes, including new files. |

## Combine skills

For a change the user wants to take through the full workflow, use this order:

1. **Plan** the change, using the project's existing spec or draft when it applies.
2. **Analyze** the spec and plan for missing requirements, conflicting assumptions, and gaps in verification. Flag any decision that would materially affect implementation.
3. **QA** drafts acceptance test cases when the iteration adds, changes, or fixes behavior.
4. **Implement** once the user has requested implementation and any decisions that block it are settled. Use the QA cases to drive test-first work where appropriate.
5. **QA** verifies the finished behavior against the cases and records pass, fail, or blocked with evidence.
6. **Code review** the iteration's local changes and report any findings.

Start at the stage that fits the request. A function analysis or diff review can stand on its own. When the user asks for a plan and a readiness check, stop after presenting those results.

## Work in iterations

Choose one usable outcome with a clear acceptance check per iteration. When resuming, read the latest relevant spec, task list, and handoff. Use them to recover the current state and choose the next slice with the user.

After implementing and reviewing an iteration, record what was delivered, what was verified, any open findings or blockers, and the next candidate. Add the record to the project's existing iteration notes, spec, or task file when its conventions allow. If there is no suitable home, use `docs/iterations/<iteration-name>.md`. Link the record in the handoff to the user.

When the change introduces a meaningful security concern, such as a new API, a change to access control, or new handling of sensitive data, recommend the standalone Security review skill in the handoff. Name the part worth reviewing.
