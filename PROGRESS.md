# Progress log

## 2026-12-30 — Experiment 002: OpenFastTrace evaluation

- Scope: isolated CLI evaluation of bidirectional traceability, change impact and
  consistency management for micro-social's accepted capability-composition slice.
  [Experiment 002](experiments/002-bidirectional-traceability/) records criteria,
  all TC-01–12 outcomes, limitations, conventions and minimal-alternative comparison.
- Clean initial defaults/remotes checked; new branches created from framework
  `e1c1fe051cc079e6ba12de08b0be21feedff60fe` and micro-social
  `94e0f998ca3de3f300a056b5636c6b7f05609b5f`. beyond-codegen was consulted read-only.
- Concrete fixture/runner: `aee29070df825fd3fdcaf86c5016e1dcf8fa75a2`;
  results/evidence: `fae3467aecfc5e315729cd2cff74c78c240b214f`, published on
  micro-social `experiment/openfasttrace`. Exact versioned setup, 33 checked CLI
  invocations, expected negative results and native reports are retained there.
- Observed: native Markdown/Gherkin bidirectional and many-to-many links, stale
  revisions, orphan diagnostics and transitive coverage defects. Full scope fails
  with missing model coverage because stock CLI ignores `.qnt`; a separately
  labelled supported-artifact filter passes. Content edits without revisions and
  unoriginated scenarios are not diagnosed; semantic consistency is not checked.
- Recommendation: investigate further, not adopt/extend now. API path matcher
  configuration is an unexecuted possibility, not a secretly supplied adapter.
  The conceptual fingerprint/Git alternative was compared, not implemented.
- No approved methodology, functional baseline, open question, application
  architecture, implementation or readiness criterion was changed. Tooling audit
  risk and unsupported capabilities are explicit. Maintainer remains decision
  authority. Experimental branches are not merged or force-pushed.

---

## 2026-12-30 — Conceptual flow diagram

- Add a Mermaid diagram to the README to visualize the agreed iterative development flow, including feedback, optional formal specification and implementation conformance. The arrows do not prescribe a project-wide sequence; no new methodology or readiness criteria were adopted.

---

## 2026-12-30 — Experiment status synchronization and non-waterfall clarification

- Experiment 001 is tracked in [micro-social](https://github.com/rfranr/micro-social). Its v1.0 functional analysis baseline includes accepted decisions, functional requirements, business rules, candidate scenarios and conceptual domain models. Structured specification and derived verification artifacts are not yet established; the first proof-of-concept scope and readiness criteria remain open.
- Clarify the agreed iterative approach: activities can overlap and feed back into earlier artifacts. Readiness applies to behavior being implemented, not to the completion of every activity or open question across the project. Material ambiguities affecting that behavior must be addressed; unrelated questions may remain open.
- Keep formal specifications optional and human-approved. No functional decisions, DSL, architecture or detailed readiness gate were adopted in this documentation correction.

The earlier experiment status below is historical and superseded by this synchronization.

---

## 2026-12-30 — Scope correction and top-down baseline

**Status:** v0.2 provisional; development framework scope agreed, detailed methodology not yet validated.

### Recorded decisions
- Restrict the framework to top-down software development, starting with functional definition.
- Exclude problem/market discovery, business hypothesis validation and real-world product validation as framework phases.
- Map the functional definition to a DSL or equivalent structured representation with clear bidirectional traceability.
- Develop domain models before, during or after the initial structured specification as needed; do not prescribe a rigid order.
- Derive test specifications and optional formal specifications from the structured specification.
- Implement once the problem is sufficiently modeled.
- Repeat the process for functional additions, modifications and removals, maintaining consistency across affected artifacts.
- Treat technical verification as a cross-cutting responsibility and framework retrospective as methodology maintenance, not development phases.

### Proposed, not yet validated
- Activity names and boundaries in README.md.
- Artifact identifiers, mapping representation, readiness criteria, agent roles and process metrics.
- Independent conformance checks and specific change-impact procedures.

### Experiment status and next proposed milestone
Social Microcommunities remains Experiment 001. Its event/community concept is context, not an approved functional specification. Its business discovery is a separate responsibility. The next in-scope activity is to document and agree on the functional definition for the chosen software scope, then experiment with its structured representation and domain models.

### Open questions
- How should natural-language functional requirements and structured specifications be linked and versioned?
- How should domain models and structured specifications remain consistent?
- Which test artifacts can be derived reliably, and when are formal specifications worthwhile?
- What constitutes sufficient modeling for implementation?
- How can a functional change propagate through artifacts without traceability loss?

---

## 2026-12-30 — Framework initialization (historical; scope superseded above)

**Status:** v0.1 baseline; exploratory, not validated.

### Recorded decisions
- Establish a separate reusable framework repository in the beyond-codegen family.
- Use Social Microcommunities as the first concrete experiment.
- Preserve a distinct home for methodology, phases, templates, agents, metrics and experiments.
- Document the development process itself so it can be repeated or refined.

### Proposed, not yet validated
- Eight-phase iterative lifecycle described in README.md.
- Evidence-driven phase gates, explicit human approvals and reusable artifacts.
- Candidate process metrics and a retrospective after experiments.

### Experiment status
- Initial intuition: aggregate events and enable communities around those events.
- The owner reported concern about existing competition from preliminary exploration.
- No referenced competitor dataset, customer interviews, market sizing or validated demand has been imported into this repository.
- A related concert discovery idea (easy access to music previews) remains an exploratory alternative, not a selected product direction.

### Next proposed milestone
Define the problem space and the evidence required to determine whether it merits further investigation. Agree on the first phase contract before conducting structured research.

### Open questions
- Which user segment and use cases are relevant?
- What measurable conditions would justify advancing, pivoting or stopping?
- Which activities are suitable for agent automation, and which require human participation or approval?
- How will the framework itself be evaluated against alternative ways of working?

**Historical note:** The eight-phase lifecycle, business discovery activities and product validation recommendations above were an overly broad initial proposal. They are superseded by the v0.2 scope correction; they are retained solely as a record of the experiment's evolution.
