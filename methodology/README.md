# Methodology

This directory defines the reusable top-down software development methodology, independent of a particular product, language or tool.

## Working principles

- Functional definition comes before implementation.
- Represent required behavior in a structured specification (DSL or equivalent) that is explicitly traceable to natural-language functional requirements.
- Develop domain models and structured specifications in an iterative, mutually informing manner.
- Derive verification artifacts from the structured specification; use formal specifications when justified, not as a mandatory step.
- Reach an agreed degree of problem modeling before implementation.
- Keep technical verification and conformance evidence independent of implementation claims where possible.
- Evolve functionality by changing the functional definition and consistently updating all affected artifacts.
- Maintain bidirectional traceability across artifacts and preserve change history.
- Keep the framework independent of specific languages, models, tools and architectural patterns.

## Behavioral coverage and contract boundaries

For each scoped operation, consider the following in the functional definition and structured specification before deriving verification artifacts:

- Valid behavior and expected outcomes.
- Invalid inputs, invalid operations or state transitions, and expected rejection or other agreed outcomes.
- Boundary cases (including equality, empty values or limits where meaningful).
- Preconditions, postconditions and invariants; identify which must be maintained by the operation and which are caller obligations.
- Frame conditions: which state must remain unchanged, including on rejected operations.

A caller-owned precondition is legitimate when the contract explicitly identifies the responsible boundary/caller and how it guarantees the condition. If that responsibility is not implemented or verified, record the limitation; do not claim that the operation enforces it. Do not silently exclude materially relevant invalid or boundary behavior: ask for human clarification when semantics are missing, or record a justified, agreed scope exclusion. A bounded contract does not require inventing error policies for all possible inputs.

Derive traceable executable tests or other suitable verification for the applicable agreed cases. Exercise actual implementation behavior, including rejection and state preservation when specified. Independently evaluating a predicate against deliberately invalid sample data checks the predicate, not the implementation's rejection behavior. Record separately what is enforced, assumed and verified. Passing valid-input tests alone does not establish robustness or complete acceptance.

Reassess affected existing contracts and Implementation metadata when applying this rule. Keep the process iterative and technology-neutral; no new DSL, test framework, report format or formal method is required.

## Scope boundary

Business and product discovery are external to this methodology. Business rules and functional requirements are inputs to development; assessing whether a market opportunity exists is not part of this framework.

## Framework evolution

The framework itself is experimental. A proposed methodology change should identify its motivation, affected activities, experiment evidence, expected benefit and risks. Record approval and update the changelog when adopted. Retrospectives are a maintenance practice, not a development phase.

## Open research topics

Functional analysis, domain modeling, DSL design, specification traceability, test derivation, formal methods, conformance verification and incremental change-impact analysis. Investigate candidate methods without mandating them in advance.
