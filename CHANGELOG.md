# Changelog

Framework changes are recorded here. Experiment-specific updates belong in the corresponding experiment records and PROGRESS.md.

## v0.3 — 2026-12-30

- Adopt an operational documentation guard: preserve authoritative knowledge and executable evidence, avoid redundant narrative, and require human approval before adding standalone narrative documents. No tooling or verification changes; evaluate during the next functional iteration.

- Remove the redundant functional iteration prompt template; keep the minimal invocation and operational guidance together in `agents/README.md`. No methodology change.

- Operational documentation: make `agents/README.md` the compact entry point, simplify the functional iteration prompt, and introduce provisional context-efficiency guidance (scoped reads, fresh sessions per slice, concise verification output). Existing verification and human approval rules remain unchanged; no methodology version increment or new tooling.

- Documentation addition: reusable functional iteration prompt derived from micro-social. No new methodology rule or version increment.

- Adopt scope-specific behavioral coverage: valid and invalid paths, boundary cases, preconditions with explicit responsibility, postconditions, invariants and state preservation on rejection.
- Require material negative-path ambiguities or exclusions to be resolved or explicitly agreed before claiming conformance. Distinguish invalid predicate fixtures from verification of actual implementation rejection.
- Reassess existing contracts and requirement Implementation status against applicable acceptance evidence. The method remains iterative and tool-independent; no new tool, mandatory DSL, formal method or project-wide gate is introduced.
- Motivation: Experiment 001 exposed valid-input conformance that does not establish invalid-input handling. Existing experiment code is not changed by this release.

## v0.2 — 2026-12-30

Documentation clarification (2026-12-30): explicitly distinguish iterative, overlapping activities from sequential project-wide gates. Readiness concerns the behavior being implemented, without requiring unrelated open questions to be closed. Formal specification remains optional; detailed readiness criteria are still provisional.

- Add a minimal per-requirement Implementation status (Pending, Partial, Implemented), independent of functional approval and requiring traceable acceptance evidence for completion.
- Record Gherkin and YAML + CEL as complementary provisional structured specification candidates after the bounded micro-social experiment. Document the outstanding navigation, duplication, annotation, change-impact and semantic verification checks; no mandatory stack or new methodology gate is adopted.
- Register StrictDoc as the first provisional traceability candidate; preserve tool/IDE independence and document the outstanding change-impact limitations. Clarify that a lightweight functional DSL precedes optional formal refinement; no DSL or mandatory tool is adopted.
- Illustrate the agreed non-waterfall development flow with a Mermaid diagram in the README; no methodological changes.
- Correct the scope to top-down software development beginning with functional definition.
- Replace the broad product lifecycle with functional definition, problem modeling, verification artifact derivation, implementation/conformance and iterative evolution.
- Explicitly make domain modeling and structured specification interdependent rather than sequential.
- Require explicit functional-to-structured-specification traceability and maintain links across development artifacts.
- Keep formal specification conditional; make technical verification cross-cutting.
- Remove business discovery, market analysis and product viability from the development process.
- Keep methodology retrospective as repository maintenance, not as a development phase.
- Align templates, agent instructions, candidate metrics and Experiment 001 with the corrected scope.

The detailed activities, formats and metrics remain provisional.

## v0.1 — 2026-12-30

Initial provisional baseline.

- Establish repository structure, purpose and boundaries.
- Record an eight-phase proposed lifecycle.
- Establish initial agent operating instructions and traceability principles.
- Register Experiment 001: Social Microcommunities.
- Introduce candidate metrics and a reusable work-artifact template outline.

No product hypothesis or framework effectiveness has been validated by this release.

