# Experiment 001 — Social Microcommunities

- **Status:** Functional analysis baseline recorded; problem modeling in progress.
- **Framework:** v0.2 provisional.
- **Start record:** 2026-12-30.
- **Experiment repository:** [rfranr/micro-social](https://github.com/rfranr/micro-social).

## Context

The initial project concept is to aggregate real-world events and enable small communities around them. The linked experiment repository now records a functional analysis baseline with accepted decisions distinguished from derived or proposed behavior and unresolved questions. Business discovery, competitor research and commercial viability belong to a separate responsibility outside this framework.

## Engineering experiment objectives

1. Produce an explicit, human-reviewed functional definition for the selected feature scope.
2. Represent it in a DSL or equivalent structured specification with clear bidirectional traceability.
3. Develop domain models in coordination with that specification.
4. Derive tests and optional formal specifications when necessary.
5. Implement once modeling is sufficient and record independent conformance evidence.
6. Repeat the process for functional additions, modifications and removals, tracking the effects on all affected artifacts.
7. Document lessons that could improve the reusable framework.

## Current status

The [micro-social v1.0 functional analysis baseline](https://github.com/rfranr/micro-social/blob/93d1ec568b0c9f23950e07c84181ded57435ace9/README.md) contains 19 functional requirements, 27 business rules, 12 candidate scenarios and 7 decision records, with statuses distinguishing accepted from derived or proposed content. Conceptual domain models, relationships, policies and lifecycles are also recorded. The [open questions](https://github.com/rfranr/micro-social/blob/main/discovery/open-questions.md) include the scope and acceptance criteria of the first proof of concept.

The functional definition and domain modeling activities are therefore already underway. The structured representation, bidirectional functional-to-specification mapping, derived test specifications, optional formal specifications, implementation and conformance evidence are not yet established. No DSL, architecture, technology stack or formal technique has been selected. The baseline does not imply implementation readiness.

## Isolated traceability evaluation

[Experiment 002 — Bidirectional traceability with OpenFastTrace](../002-bidirectional-traceability/)
uses the accepted capability-composition slice (RF-014, RN-009/010/012, DD-003).
Its Markdown/Gherkin/Quint fixtures, CLI runner and actual TC-01–12 evidence are
isolated on micro-social's `experiment/openfasttrace` branch at
`fae3467aecfc5e315729cd2cff74c78c240b214f`. Native Markdown/Gherkin links and
revision/coverage diagnostics were demonstrated; direct Quint import, automatic
content-change diagnosis and semantic consistency were not. The recommendation
is further investigation, not adoption. These are non-normative experimental
representations, not a selected DSL, approved acceptance suite or implementation
readiness decision; the functional baseline and open questions remain unchanged.

## Next proposed activities

Continue refining the functional definition and domain models while experimenting with a traceable DSL or equivalent structured representation. Identify a coherent functional scope for the first proof of concept and the open questions relevant to it. Modeling and verification can uncover new questions and feed back into the functional definition; unrelated unresolved questions need not block these activities. Implementation of affected behavior remains subject to sufficient modeling and agreed acceptance criteria. No project-wide sequential phase gate or new artifact format has been adopted.

## Framework feedback

Record what worked, what failed, assumptions made by agents, human interventions, time spent, traceability gaps, change-impact findings and candidate methodology improvements.

The initial v0.1 business-discovery framing has been superseded by the v0.2 scope decision. Its historical record is retained in the repository progress log and Git history.
