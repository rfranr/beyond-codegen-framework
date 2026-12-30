# Experiment 001 — Social Microcommunities

- **Status:** Eight of 19 requirements have bounded implementation evidence; contract-boundary review pending.
- **Framework:** v0.2 used for the recorded implementation iterations; v0.3 adopted for subsequent work.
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

The functional definition and domain modeling activities are underway. A [minimal StrictDoc feasibility experiment](https://github.com/rfranr/beyond-codegen-framework/blob/a223d425b954d7372ad39427d4a3d3b26e2e60a3/experiments/strictdoc.md) has reported bidirectional Markdown-to-Quint range links. StrictDoc is now the first provisional traceability candidate; and a [structured functional specification experiment](https://github.com/rfranr/micro-social/tree/fde52404b856d43381cebfdda9a23a6dc4260baf/experiments/structured-functional-specification) has now explored Gherkin and YAML + CEL for RF-014, RN-009, RN-012 and DD-003.

**Reviewed result:** the isolated experiment adds four artifacts (80 lines) and a 39-line report, with no modification to the functional baseline. Two Gherkin scenarios were parsed, five supplied CEL transition cases were evaluated (including invalid states), and eight StrictDoc relationships were checked in generated HTML, as reported by the experiment. Review of the commit and original requirements found the scoped intersection and preservation constraints consistent; the tools were not independently rerun. The examples describe suspension and restoration, while CEL checks general postconditions at each non-root node in an assumed valid hierarchy. No automated semantic synchronization, application tests or exhaustive verification were demonstrated.

Gherkin and YAML + CEL are complementary provisional candidates, alongside StrictDoc for traceability. No mandatory DSL, runtime, architecture or formal technique has been selected. The baseline does not imply implementation readiness.

## Iteration evidence and v0.3 finding

At [micro-social main 95a982d](https://github.com/rfranr/micro-social/tree/95a982dbfdbc3f1ce1eefc78bd414627dc4454b0), eight requirements have scoped implementation records (RF-001, RF-002, RF-003, RF-004, RF-010, RF-011, RF-012 and RF-014). The latest iteration reported 38 domain tests, 21 specification tests, typecheck, 10 LSP regressions and StrictDoc export passing; execution was not independently repeated. The earlier feasibility records above are historical.

Review of [RF-010 scheduling code](https://github.com/rfranr/micro-social/blob/95a982dbfdbc3f1ce1eefc78bd414627dc4454b0/domain/events.ts) and its approved contract shows that valid future times are caller preconditions, not runtime rejection checks. Negative CEL fixtures and conformance under admissible inputs do not establish rejection of invalid input. Earlier scope decisions remain historical; the human approved the [v0.3 coverage rule](../../methodology/README.md#behavioral-coverage-and-contract-boundaries) in response. Next apply a scoped audit of existing contracts, review responsibility for preconditions and derive missing applicable acceptance cases. Do not silently introduce new error semantics or claim the audit is complete.

## Next proposed activities

Review existing bounded contracts and acceptance evidence under v0.3 before extending functional scope. Then continue with real functional slices, starting from the authoritative functional definition and domain models. Use Gherkin for scenarios and CEL for general rules only where they add value; use StrictDoc provisionally for traceability. Derive acceptance tests and consider Quint only if formal verification is justified. Identify open functional questions that affect the selected behavior before implementing it; unrelated questions may remain open. No project-wide gate or new infrastructure is required.

## Remaining verification

| Open question | Minimal verification |
| --- | --- |
| Authoritative functional documents | Link DSL artifacts directly to original requirements, without copying their text. Avoid maintaining the same scenario in both Markdown and Gherkin. |
| Navigation and IDE independence | Follow links in both directions in actual exported HTML; verify a low-friction editor workflow without making an IDE a dependency. |
| Traceability overhead and granularity | Measure the annotation burden on a real slice; where useful, link to individual scenarios or constraints rather than the same whole artifact. |
| Change impact in both directions | Modify a requirement and then a DSL/model independently; verify that affected links are identified for human review, including broken or removed references. Try Git comparison against a reviewed baseline before adding tooling. |
| Semantic consistency | Check that changed requirements, scenarios and constraints still agree; demonstrate a deliberately inconsistent case. Manual review is the fallback; valid links and passing sample expressions are not proof of agreement. |
| Derived verification | Derive and run acceptance tests for the modeled slice; distinguish Gherkin syntax parsing and CEL sample evaluation from implementation conformance. |

These are open framework experiments, not prerequisites for all modeling. Keep manual traceability and impact review for the affected slice until a minimal automated mechanism is justified. Do not implement behavior whose functional semantics or acceptance criteria remain materially unresolved; unrelated framework and project questions need not block progress.

## Framework feedback

Record what worked, what failed, assumptions made by agents, human interventions, time spent, traceability gaps, change-impact findings and candidate methodology improvements.

The initial v0.1 business-discovery framing has been superseded by the v0.2 scope decision. Its historical record is retained in the repository progress log and Git history.
