# Templates

Reusable, technology-neutral development artifacts belong here. Create or refine concrete templates when an experiment demonstrates a need.

Agent invocation and operating instructions are in [agents/README.md](../agents/README.md).

## Candidate templates

- Functional requirement: identifier, natural-language behavior, relevant rules, scenarios, constraints and unresolved questions.
- Structured specification record: identifier, DSL or equivalent representation, source functional requirement links and version.
- Domain model record: entities, relationships, state, operations, preconditions and responsible guarantor, postconditions, invariants, frame conditions and related specification elements.
- Verification specification: source specification links, test scenario or property (valid, invalid and boundary cases where applicable), expected result including state preservation on rejection, scope exclusions and evidence; optional formal representation if justified.
- Traceability record: source and target artifact identifiers, relationship, version and unresolved inconsistencies.
- Functional change record: addition, modification or removal; rationale, affected requirements, impacted artifacts, verification plan and approval.
- Decision record: options, trade-offs, decision maker, approval, date and consequences.
- Activity contract: inputs, activities, outputs, traceability and readiness criteria.
- Framework retrospective: observed results, cost, failures and proposed improvements; maintenance only.

These are proposed artifact types, not mandatory files or schemas. Avoid documentation that does not improve understanding, traceability, verification or reproducibility.
