# Beyond Codegen Framework

**Beyond generating code. Model the problem before implementing it.**

An experimental framework for top-down, specification-driven, AI-assisted software development with end-to-end traceability and verifiable implementation.

## Scope

The framework begins with the **functional definition** of the software to be developed. It investigates how to transform that definition into explicit, traceable models and specifications, derive verification artifacts, implement the modeled behavior and evolve the software consistently.

**In scope:** functional definition, structured specifications, domain modeling, derivation of tests and optional formal specifications, implementation, technical conformance and iterative functional changes.

**Out of scope:** market research, business opportunity discovery, competitor analysis, commercial viability, validation of market demand and other business or product discovery activities. These are separate responsibilities and may provide inputs to the framework.

## Status

**v0.2 — provisional working baseline.** The top-down scope and conceptual flow have been agreed. Specific activity boundaries, artifact formats, tools, modeling languages and acceptance criteria remain subject to experimentation and human approval.

## Proposed development flow

| Activity | Purpose |
| --- | --- |
| 1. Functional definition | Describe required behavior, business rules, use cases and constraints in natural language. |
| 2. Problem modeling | Represent the functional definition in a DSL or equivalent structured specification, with explicit traceability; develop domain models alongside it. |
| 3. Verification artifacts | Derive test specifications from the structured specification and, where necessary, formal specifications or properties. |
| 4. Implementation and conformance | Implement once the problem is sufficiently modeled; check independently that the implementation conforms to the modeled behavior. |
| 5. Evolution | Add, modify or remove functionality by returning to the functional definition and propagating changes through affected artifacts. |

Domain modeling and structured specification are mutually informing activities, not a strictly ordered sequence. Verification is a cross-cutting responsibility rather than a final standalone phase. Formal specification is optional and justified by the problem. The framework is iterative, not a one-pass waterfall process. The listed activities are not project-wide sequential phases: they may overlap, repeat and feed back into one another. Implementation readiness concerns the functional scope being implemented; unrelated open questions need not prevent progress. The exact criteria for sufficient modeling and readiness remain subject to human agreement.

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

## Repository organization

- [methodology/](methodology/): principles and methodology evolution.
- [phases/](phases/): reusable development activity contracts.
- [templates/](templates/): reusable, traceable working artifacts.
- [agents/](agents/): agent responsibilities and operating constraints.
- [metrics/](metrics/): framework effectiveness and process quality.
- [experiments/](experiments/): concrete applications and evidence.
- [AGENTS.md](AGENTS.md): repository-wide agent instructions.
- [PROGRESS.md](PROGRESS.md): progress and decision log.
- [CHANGELOG.md](CHANGELOG.md): framework changes.

## First experiment

[Experiment 001 — Social Microcommunities](experiments/001-social-microcommunities/) is the first proposed application of the framework. Its business viability is outside this repository's scope. Development work begins from its functional definition. The experiment repository [micro-social](https://github.com/rfranr/micro-social) already records a functional analysis baseline and conceptual domain models; structured specification work is still pending.

## Related project

[beyond-codegen](https://github.com/rfranr/beyond-codegen) investigates specification-driven implementations and independent conformance verification. This framework extends that investigation to the earlier functional definition and modeling activities and the evolution of functionality over time.
