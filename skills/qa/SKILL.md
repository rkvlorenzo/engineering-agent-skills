---
name: qa
description: Create requirement-linked acceptance test cases and verify behavior against them. Use before implementing a feature or bug fix, or when checking whether a finished change meets its spec.
---

# QA

Use the request, spec, and acceptance criteria to define how to tell whether the change works. Follow the project's test conventions and scale coverage to the scope and risk.

## Design test cases

1. Identify the requirements and observable outcomes. Reuse existing cases and tests that cover them. Flag unclear expectations that would change the expected result.
2. Write cases with an ID, the requirement or acceptance criterion, setup and inputs, the action to take, and the expected result. Cover the main flow and relevant boundaries, failure paths, and regressions. Mark which cases are candidates for automation and which need manual checks.
3. Use the project's existing test plan or spec to record the cases. If no test plan exists and the project uses separate artifacts, keep a `qa.md` beside the spec. For work without a spec or test plan, include the cases in the handoff. Give the implementor the cases in an order that establishes the core behavior first.

## Verify the change

1. Use the cases agreed for the change. Run the automated checks or perform the manual steps through the normal project entry points. Compare the observed behavior with the expected result for each case.
2. Record each case as **Pass**, **Fail**, or **Blocked**. Include the command or steps and a brief observation. For a failure, describe the discrepancy. For a blocked case, identify what is needed to run it.
3. Summarize coverage and open issues, then link to the cases and results. Route fixes to Implement and flag any case whose expected behavior needs a product decision.
