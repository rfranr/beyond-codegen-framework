# Agent operating instructions

## Scope and authority

These rules apply throughout the repository. The framework is experimental. The human maintainer is the decision authority for methodology, scope, functional decisions, architecture, implementation-readiness decisions and acceptance criteria.

- For maintenance of this framework repository, read README.md, PROGRESS.md, CHANGELOG.md and relevant activity and experiment records before starting work.
- For a product functional iteration, use [agents/README.md](agents/README.md) as the compact operational entry point at the agreed revision; consult only relevant additional materials. Do not preload framework maintenance history.
- Limit framework work to top-down software development starting from functional definition. Business discovery, market research and commercial validation are separate responsibilities.
- Treat confirmed human decisions as authoritative. Proposals are not approvals.
- Do not silently expand scope, modify the conceptual process, mandate a DSL, language, tool, architecture or formal technique, or introduce functional behavior without explicit human approval.
- Investigate and propose alternatives; identify unresolved choices and trade-offs.
- Keep reusable methodology separate from experiment-specific artifacts.
- Preserve historical records; correct superseded decisions transparently.

## Specification and traceability

- Keep functional definition in natural language as the starting point. Identify ambiguity, contradictions and missing decisions; do not silently resolve them.
- Make the relationship between functional requirements and their DSL or equivalent structured representation explicit and bidirectional.
- Develop domain models and structured specifications together when useful; do not enforce an artificial order between them.
- Derive test specifications from the structured representation. Introduce formal specifications when justified and approved, not by default.
- Apply the [behavioral coverage rule](methodology/README.md#behavioral-coverage-and-contract-boundaries): consider valid, invalid and boundary cases, preconditions and their responsible guarantor, postconditions, invariants and state preservation on rejection. Ask for human approval of material ambiguities or justified scope exclusions; do not silently make invalid-input behavior a caller obligation.
- Derive and execute checks for agreed negative behavior against the actual implementation; negative predicate fixtures alone do not prove implementation rejection. Record unverified preconditions and scope limits, and reassess Implementation status when acceptance evidence is incomplete.
- Identify the source, dependencies and version of each relevant artifact; distinguish proposed behavior from accepted behavior.
- Do not treat generated tests as proof of correctness. Record what was actually checked, how it was checked and what remains unverified.
- Keep verification independent of implementation claims where practicable.
- Never fabricate tests, conformance results, measurements or approvals.

## Implementation and evolution

- Implement only behavior that is sufficiently modeled and has agreed relevant acceptance criteria. Do not treat the activities as sequential project-wide gates; unresolved questions outside the affected scope may remain open.
- Do not introduce behavior, change functional semantics or remove requirements solely at the implementation layer.
- For functional additions, modifications or removals, first assess impact on the functional definition, then on linked specifications, models, tests, optional formal artifacts and implementation. Update or retire affected artifacts and rerun relevant checks.
- Record any deviations and unresolved inconsistencies. Do not claim conformance without evidence.
- Maintain the requirement's separate `Implementation` field (Pending, Partial, Implemented) in its authoritative source. Set Implemented only when all accepted behavior is implemented and applicable acceptance checks have passed with traceable evidence. Reassess after relevant changes; do not alter functional approval or create a separate progress register for this purpose.

## Execution

- Before material changes, state the intended scope and deliverables.
- Maintain PROGRESS.md and relevant experiment records as work progresses.
- Update CHANGELOG.md for framework changes; distinguish proposals from adopted changes.
- Use small, descriptive commits; do not force-push or overwrite others' work.
- Keep secrets, participant identifiers and confidential data out of this public repository.
- Stop and ask when scope, authorization, behavior or acceptance criteria are ambiguous.

## Readiness and review

The readiness to implement should be based on agreed functional scope, sufficient modeling, traceability and verification criteria appropriate to the change. The precise gate is experimental and requires human agreement. Technical conformance is checked throughout development; it is not a substitute for functional clarification.

These instructions are an initial working agreement, subject to explicit human review and refinement.
