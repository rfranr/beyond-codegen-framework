# Beyond Codegen Framework

**Beyond generating code. Model the problem before implementing it.**

An experimental framework for top-down, specification-driven, AI-assisted software development with end-to-end traceability and verifiable implementation.

## Scope

The framework begins with the **functional definition** of the software to be developed. It investigates how to transform that definition into explicit, traceable models and specifications, derive verification artifacts, implement the modeled behavior and evolve the software consistently.

**In scope:** functional definition, structured specifications, domain modeling, derivation of tests and optional formal specifications, implementation, technical conformance and iterative functional changes.

**Out of scope:** market research, business opportunity discovery, competitor analysis, commercial viability, validation of market demand and other business or product discovery activities. These are separate responsibilities and may provide inputs to the framework.

## Status

**v0.3 — provisional working baseline.** The top-down scope and conceptual flow have been agreed. Specific activity boundaries, artifact formats, tools, modeling languages and acceptance criteria remain subject to experimentation and human approval.

## Proposed development flow

| Activity | Purpose |
| --- | --- |
| 1. Functional definition | Describe required behavior, business rules, use cases and constraints in natural language. |
| 2. Problem modeling | Represent the functional definition in a DSL or equivalent structured specification, with explicit traceability; develop domain models alongside it. |
| 3. Verification artifacts | Derive test specifications from the structured specification and, where necessary, formal specifications or properties. |
| 4. Implementation and conformance | Implement once the problem is sufficiently modeled; check independently that the implementation conforms to the modeled behavior. |
| 5. Evolution | Add, modify or remove functionality by returning to the functional definition and propagating changes through affected artifacts. |

Domain modeling and structured specification are mutually informing activities, not a strictly ordered sequence. Verification is a cross-cutting responsibility rather than a final standalone phase. Start with the simplest functional DSL or equivalent structured specification that captures the behavior. Derive tests from it and introduce formal models (such as Quint) only when the behavior justifies them; do not make formal modeling the default first step. The framework is iterative, not a one-pass waterfall process. The listed activities are not project-wide sequential phases: they may overlap, repeat and feed back into one another. Implementation readiness concerns the functional scope being implemented; unrelated open questions need not prevent progress. The exact criteria for sufficient modeling and readiness remain subject to human agreement.

### Conceptual flow

```mermaid
flowchart TD
    F[Functional definition] <--> S[Structured specification / DSL]
    F <--> M[Domain models]
    S <--> M
    S <--> T[Test specifications]
    S <-.-> V[Optional formal specification]
    S --> I[Implementation]
    T --> I
    I --> C[Conformance verification]
    T --> C
    V -.-> C
    C -->|Feedback and refinement| F
```

Arrows express relationships, derivation and feedback, not mandatory completion order. Dashed arrows denote optional formal specification. Implementation is scoped to sufficiently modeled behavior with agreed acceptance criteria; verification and feedback occur throughout development. Functional additions, modifications and removals re-enter at the functional definition.

### Behavioral coverage and contract boundaries

Before implementing a scoped operation, identify applicable valid paths, invalid paths, boundary cases, preconditions, postconditions, invariants and state preservation on rejection. Specify the expected outcomes or explicitly justify exclusions. A caller-owned precondition must identify who guarantees it and how that guarantee is established; an unverified caller obligation is a scope limitation, not evidence that invalid input is rejected. Resolve material ambiguities with the human maintainer.

Derive executable checks from the agreed specification, including negative and boundary behavior where applicable. Distinguish testing a specification predicate on invalid data from testing the implementation's response to invalid input. See the [methodology](methodology/README.md#behavioral-coverage-and-contract-boundaries) for the reusable coverage rule. This applies to the selected scope, not as a project-wide gate or a mandatory new tool.

### Requirement implementation status

Record `Implementation` alongside the existing functional approval status in the authoritative requirement, without a separate progress register. For Markdown, use one field such as `**Implementation**: Pending`.

| Implementation | Meaning |
| --- | --- |
| Pending | No implementation of the requirement's behavior. |
| Partial | Some behavior is implemented, or full acceptance has not yet been verified. |
| Implemented | All accepted behavior is implemented and the applicable acceptance checks have passed, with traceable evidence. |

Functional approval (`Accepted`, `Derived`, `Proposed`, or equivalent) is independent of implementation progress. Modeling, linked specifications and passing syntax checks do not establish implementation. Update the implementation field after verification; reassess it when the requirement, implementation or acceptance criteria change. If accepted behavior or its applicable verification is incomplete, use Partial; do not infer invalid-input handling from conformance under preconditions. An agent must not change functional approval or declare complete implementation without supporting evidence. This convention tracks progress per requirement, not a project-wide phase gate.

## Traceability

The central relationship is between the functional definition and its structured representation. The other artifacts should preserve an explicit, navigable chain back to that definition, in both directions.

```text
Functional definition / requirements
         ↕
Structured specification (DSL or equivalent) ↔ Domain models
         ↕
Test specifications / optional formal specifications
         ↕
Implementation and conformance evidence
```

These relationships may be many-to-many; the diagram is conceptual, not a mandated schema. The identifier strategy, mapping format and consistency checks remain open for experimentation.

When functionality changes, identify impacted requirements, specifications, models, verification artifacts and implementation. Update or retire affected artifacts and recheck conformance. Do not silently introduce behavior through code that is absent from the functional definition.

### First traceability candidate — StrictDoc (provisional)

StrictDoc is the first tooling candidate for explicit bidirectional links between natural-language requirements and structured specifications. It is not a mandatory framework dependency, a chosen DSL, or a semantic consistency checker.

The [minimal StrictDoc 0.33.1 experiment](https://github.com/rfranr/beyond-codegen-framework/blob/a223d425b954d7372ad39427d4a3d3b26e2e60a3/experiments/strictdoc.md) reported direct Markdown ↔ Quint range links without a custom adapter; navigation was inspected in exported HTML, not tested in an editor. Requirement changes appeared in the changelog, but model changes did not produce an impact warning. [OpenFastTrace](https://github.com/rfranr/micro-social/blob/fae3467aecfc5e315729cd2cff74c78c240b214f/experiments/openfasttrace/RESULTS.md) is not the first candidate: its tested CLI ignored Quint and did not detect same-revision content changes.

Keep traceability independent of the DSL and IDE. Treat content-change detection and impact review as separate responsibilities: Git-based comparison against a reviewed baseline is a possible minimal complement, not yet validated. Changes to either endpoint must trigger review of affected relationships; valid links alone do not prove semantic agreement.

### Structured specification candidates (provisional)

The [bounded micro-social experiment](https://github.com/rfranr/micro-social/blob/fde52404b856d43381cebfdda9a23a6dc4260baf/experiments/structured-functional-specification/REPORT.md) evaluated Gherkin and YAML + CEL with StrictDoc against hierarchical capability composition. The approaches are complementary, not mandatory layers.

| Candidate | Responsibility | Status |
| --- | --- | --- |
| StrictDoc | Bidirectional requirement-to-artifact navigation | Provisional; exported HTML links inspected |
| Gherkin | Functional use cases and concrete behavioral scenarios | Provisional; parsed, not executed |
| YAML + CEL | General rules and constraints expressed as executable predicates | Provisional; sample states evaluated |
| Quint | Formal modeling and verification when justified | Optional; not the default functional DSL |

Use only the representations that add value to the selected functional slice. Gherkin does not require Cucumber or step bindings at the modeling stage; CEL evaluation is not formal verification of the full system. Keep authoritative requirements and scenarios in a single place.

Proceed with real functional slices using these candidates where useful. The [remaining verification questions](experiments/001-social-microcommunities/README.md#remaining-verification) are not project-wide blockers; review affected links and semantics manually until a minimal change-impact workflow is validated. Do not introduce new infrastructure without a demonstrated need. Formal modeling remains optional and implementation requires sufficiently modeled behavior and agreed acceptance criteria.

## Repository organization

- [methodology/](methodology/): principles and methodology evolution.
- [phases/](phases/): reusable development activity contracts.
- [templates/](templates/): reusable, traceable working artifacts, including the [functional iteration prompt](templates/functional-iteration.md).
- [agents/](agents/README.md): compact operational entry point for product iterations, context efficiency and candidate agent roles.
- [metrics/](metrics/): framework effectiveness and process quality.
- [experiments/](experiments/): concrete applications and evidence.
- [AGENTS.md](AGENTS.md): repository-wide agent instructions.
- [PROGRESS.md](PROGRESS.md): progress and decision log.
- [CHANGELOG.md](CHANGELOG.md): framework changes.

## First experiment

[Experiment 001 — Social Microcommunities](experiments/001-social-microcommunities/) is the first proposed application of the framework. Its business viability is outside this repository's scope. Development work begins from its functional definition. The experiment repository [micro-social](https://github.com/rfranr/micro-social) records the functional baseline and iterative bounded domain implementations with traceable specifications and acceptance evidence. The experiment record describes the v0.3 contract-boundary finding and pending audit.

## Related project

[beyond-codegen](https://github.com/rfranr/beyond-codegen) investigates specification-driven implementations and independent conformance verification. This framework extends that investigation to the earlier functional definition and modeling activities and the evolution of functionality over time.
