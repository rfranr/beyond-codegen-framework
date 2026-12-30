# Development activities

This directory will contain reusable activity contracts. The top-down scope is agreed; names, boundaries and detailed criteria are provisional.

| ID | Activity | Proposed outcome |
| --- | --- | --- |
| 01 | Functional definition | A clear natural-language definition of required behavior, rules, scenarios and constraints. |
| 02 | Problem modeling | A DSL or equivalent structured specification explicitly linked to the functional definition, together with consistent domain models. |
| 03 | Verification artifacts | Test specifications derived from the structured specification and optional formal specifications or properties where justified. |
| 04 | Implementation and conformance | Implementation of sufficiently modeled behavior and evidence of technical conformance. |
| 05 | Evolution | Functional additions, modifications or removals propagated through affected artifacts with updated conformance evidence. |

## Relationships and iteration

- Functional definition is the starting point.
- Structured specification and domain modeling may be developed before, during or after one another as clarity emerges.
- Verification artifact derivation and consistency checking may reveal gaps requiring revisions to earlier artifacts.
- Activities may overlap, repeat and feed back into one another; the identifiers are not sequential project-wide phase gates.
- Implementation of a functional scope begins only once its behavior is sufficiently modeled according to agreed readiness criteria. Open questions that do not affect that scope need not block progress.
- Evolution re-enters the process at the functional definition, with change impact carried down to affected specifications, models, verification artifacts and implementation.

Technical verification is cross-cutting. Formal methods are optional. Business discovery and product viability validation are outside this development process; framework retrospectives are a separate maintenance activity.

## Behavioral coverage

- Activities 01–02 identify applicable valid, invalid and boundary behavior, preconditions and responsibility for their enforcement, postconditions, invariants and state preservation on rejection. Resolve material ambiguities or agree explicit scope exclusions.
- Activity 03 derives checks for agreed behavior, including negative and boundary cases; distinguish predicate verification from actual implementation rejection.
- Activities 04–05 verify actual results and reassess affected acceptance evidence and Implementation status. Caller obligations not demonstrably guaranteed remain limitations.

See the [behavioral coverage rule](../methodology/README.md#behavioral-coverage-and-contract-boundaries). These are scope-specific, iterative responsibilities, not additional sequential phases.

## Activity contract

Future contracts should specify purpose, prerequisites, inputs, outputs, traceability obligations, human/agent responsibilities, verification and readiness criteria, and allowable iteration. The exact contract format is not yet fixed.
