# Software Engineering Skills for AI Agents

A Markdown library of software engineering skills and workflows. Use it with a coding agent that can read local files and has the tools and permissions needed for the task.

## Quick start

Open your agent in the project you want to work on. Replace `<toolkit-path>` with the absolute path to this checkout.

To run one skill, point the agent to its `SKILL.md`:

> Read `<toolkit-path>/skills/code-review/SKILL.md` and follow it to review the local changes in my current project.

To start an engineering iteration, point the agent to the set:

> Read `<toolkit-path>/sets/engineering.md` and use it in my current project. Plan CSV export for the report and check whether the plan is ready to implement.

You can also give the agent this README and ask it to choose a skill for your task.

## Skills

| Skill | Use it to |
| --- | --- |
| [Analyze](skills/analyze/SKILL.md) | Investigate behavior, evaluate a function for improvements or optimizations, or check that project artifacts agree. |
| [Code review](skills/code-review/SKILL.md) | Review local changes, including new files, for bugs, regressions, and missing tests. |
| [Implement](skills/implement/SKILL.md) | Build and verify a concrete change from a request, spec, or approved plan. |
| [Init FastAPI app](skills/init-fastapi-app/SKILL.md) | Scaffold a local FastAPI app with uv, a health endpoint, and a pytest smoke test. |
| [Init React app](skills/init-react-app/SKILL.md) | Scaffold a local React app with Vite, TypeScript, npm, and Tailwind CSS. |
| [Plan](skills/plan/SKILL.md) | Investigate an engineering request, write a spec, and produce an implementation plan. |
| [QA](skills/qa/SKILL.md) | Create acceptance test cases and verify the finished behavior against them. |
| [Refactor](skills/refactor/SKILL.md) | Find or apply structural improvements while preserving behavior. |
| [Security review](skills/security-review/SKILL.md) | Inspect code and configuration for security weaknesses and recommend fixes. |

## Skill sets

A skill set is a Markdown file that links related skills and explains when to use them together.

- [Engineering set](sets/engineering.md) guides each project iteration from planning through review and handoff.
- [Refactoring set](sets/refactoring.md) finds cleanup opportunities or applies and reviews a selected refactor.

To make your own set, create `sets/<set-name>.md` with relative links to its skills. Describe when to use each skill, the order when they work together, and where the workflow should stop. Add a link here if you want agents to discover it from the catalog.

## Add a skill

Create `skills/<skill-name>/SKILL.md` with a `name` and `description` in the frontmatter. State when to use the skill, what to inspect or do, and what to return. Add a link to the skills table so agents can discover it.
