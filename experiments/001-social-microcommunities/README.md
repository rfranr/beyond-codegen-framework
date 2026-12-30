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

The functional definition and domain modeling activities are underway. A [minimal StrictDoc feasibility experiment](https://github.com/rfranr/beyond-codegen-framework/blob/a223d425b954d7372ad39427d4a3d3b26e2e60a3/experiments/strictdoc.md) has reported bidirectional Markdown-to-Quint range links. StrictDoc is now the first provisional traceability candidate; the actual functional-to-DSL mapping for micro-social, change-impact workflow, derived tests, implementation and conformance evidence remain to be established. No DSL, architecture, technology stack or formal technique has been selected. The baseline does not imply implementation readiness.

## Next proposed activities

Select one functional slice and represent it in the simplest suitable functional DSL or equivalent structured specification, then exercise direct traceability with StrictDoc. Refine the functional definition and domain models as needed. Derive tests and consider formal modeling only if the behavior requires it; the Quint traceability fixture does not select Quint as the functional DSL. Identify a coherent functional scope for the first proof of concept and the open questions relevant to it. Modeling and verification can uncover new questions and feed back into the functional definition; unrelated unresolved questions need not block these activities. Implementation of affected behavior remains subject to sufficient modeling and agreed acceptance criteria. No project-wide sequential phase gate or new artifact format has been adopted.

## Framework feedback

Record what worked, what failed, assumptions made by agents, human interventions, time spent, traceability gaps, change-impact findings and candidate methodology improvements.

The initial v0.1 business-discovery framing has been superseded by the v0.2 scope decision. Its historical record is retained in the repository progress log and Git history.
