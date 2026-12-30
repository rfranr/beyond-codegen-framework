# Functional iteration prompt

Reusable prompt for adding, changing, removing or verifying a bounded functional slice. Fill in the placeholders and omit irrelevant project-specific constraints. The referenced framework revision and project instructions provide the permanent methodology; this prompt supplies the scope and delivery choices.

## Template

```text
Project: <repository>
Framework: <version and exact revision or approved reference>
Work branch: <branch name> from <base ref>

Address <requirement IDs and bounded functional objective>.

Read the referenced framework and existing project instructions.
Review the authoritative requirements, related rules, accepted
decisions, existing models, specifications and relevant open questions.

Follow the framework's iterative workflow:
- Clarify functional behavior and material ambiguities; obtain human
  approval before adopting unresolved semantics or expanding scope.
- Reuse or refine structured specifications and domain models together.
- Derive executable acceptance checks from the agreed specification,
  including applicable valid, invalid and boundary cases, preconditions
  and their guarantors, postconditions, invariants and rejection frames.
- Assess existing implementation before changing it; implement only
  what is missing and verify actual implementation behavior independently
  where practicable.
- Preserve bidirectional traceability, prior behavior and regressions.
- Update authoritative Implementation metadata from verification evidence;
  preserve functional approval and record unverified assumptions.

Use existing project tooling and conventions:
<existing DSLs, test commands, approved tools and project-specific rules>

Constraints:
- KISS; avoid unnecessary duplication, dependencies and architecture.
- <explicit exclusions and additional constraints for this slice>
- Do not modify the framework during the product iteration.

Delivery:
- <required verification and regression commands>
- Report actual results, limitations and remaining decisions.
- Commit incrementally and push the agreed branch.
- Do not merge without human approval.
```

The activities may overlap and feed back into earlier artifacts. Do not invent missing behavior or force changes to runtime code when existing behavior already satisfies the requirement. Negative predicate fixtures alone do not establish implementation rejection. Use the [behavioral coverage rule](../methodology/README.md#behavioral-coverage-and-contract-boundaries) and [implementation status convention](../README.md#requirement-implementation-status) for details.

## Short invocation

When the project already declares the framework reference, template, tooling and delivery conventions, a task can be as short as:

```text
Address RF-015 using Beyond Codegen Framework v0.3.
Follow the functional-iteration template.
Create feature/hierarchical-ownership from main.
```

This example comes from the micro-social experiment; the identifiers, DSLs, verification commands and branch strategy are project choices, not mandatory framework conventions. See [Experiment 001](../experiments/001-social-microcommunities/README.md).
