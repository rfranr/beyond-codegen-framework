# Progress log

## 2026-12-30 — Documentation discipline

- Human approved a documentation guard after the micro-social documentation refactor exposed redundant implementation narratives. Consolidate durable information in existing authoritative artifacts; require justification and approval for new narrative documents while retaining structured specifications, tests and traceable evidence.
- Apply the guard to the next functional slice before considering a broader documentation cleanup. No automatic enforcement or new dependencies; effectiveness remains to be evaluated.

---

## 2026-12-30 — Consolidate agent invocation

- Remove `templates/functional-iteration.md`, superseding the earlier prompt template. Keep the minimal invocation in `agents/README.md`, with templates reserved for reusable development artifacts. No workflow or verification changes.

---

## 2026-12-30 — Operational entry point and context efficiency

- Review four micro-social agent session logs: 54–94 model calls per session, approximately 1.75–5.91 million cached input tokens and 57–112k peak input context. One session retained prior RF-012 context into RF-011. Repeated project documentation reads and verbose verification outputs were observed; framework reads alone do not explain the growth.
- Make `agents/README.md` the tool-independent entry point and shorten the iteration template. Scope repository reads, prefer one session per bounded slice and concise verification outputs, without reducing applicable coverage or traceability evidence. No new dependency or methodology version.
- Next experiment: repeat a bounded iteration with the new entry point and compare session token counts, calls, context peak and actual conformance evidence. Logs differ in scope/model; quota or cost savings from this policy are not yet established. Raw session logs are not included.

---

## 2026-12-30 — Functional iteration prompt

- Document the recurring prompt structure used in micro-social iterations in `templates/functional-iteration.md`. Separate permanent framework instructions from project-specific scope, tooling and delivery choices. Include v0.3 behavioral coverage and a short invocation example. No methodology change or version increment.

---

## 2026-12-30 — v0.3 behavioral coverage and contract boundaries

- Human approved tightening the framework after reviewing micro-social: `scheduleEvent` assumes admissible future instants rather than rejecting invalid ones. Earlier bounded contracts explicitly excluded invalid-input outcomes; the finding is a methodology coverage gap, not an unauthorized implementation deviation.
- Adopt the behavioral coverage rule in methodology, activity guidance, agent instructions and templates. Expected benefit: make negative and boundary behavior and responsibility for preconditions visible before implementation; avoid confusing invalid predicate fixtures with implementation rejection. Risk: unnecessary validation or scope expansion, mitigated by agreed exclusions and caller-owned contracts.
- Next experiment action (not performed here): audit existing contracts and acceptance evidence, prioritize material gaps with human approval, and reassess Implementation status. No tooling or micro-social code changes.

---

## 2026-12-30 — Requirement implementation status

- Record the minimal per-requirement Implementation convention (Pending, Partial, Implemented), separate from functional approval. Complete implementation requires traceable acceptance evidence; partial scope or incomplete verification remains Partial. Keep the field in the authoritative requirement, without a new register or tooling.

---

## 2026-12-30 — Structured functional specification feasibility reviewed

- Review [micro-social experiment fde5240](https://github.com/rfranr/micro-social/blob/fde52404b856d43381cebfdda9a23a6dc4260baf/experiments/structured-functional-specification/REPORT.md): four artifacts (80 lines), two Gherkin scenarios parsed, five CEL transition cases evaluated and eight bidirectional StrictDoc relationships checked according to the report. Source and requirements reviewed; execution not independently repeated.
- Record Gherkin (scenarios) and YAML + CEL (general constraints) as complementary provisional candidates, not mandatory dependencies. StrictDoc remains the first traceability candidate; Quint is optional when justified.
- Track outstanding checks in [Experiment 001](experiments/001-social-microcommunities/README.md#remaining-verification): direct links to authoritative documents, duplicate scenarios, navigation, annotation burden, bidirectional impact detection, semantic consistency and derived implementation tests.
- Proceed with real functional slices and manual impact review where necessary rather than expanding tooling or waiting for every framework question to be resolved. Readiness remains specific to the behavior and agreed acceptance criteria.

---

## 2026-12-30 — First traceability candidate and lightweight modeling

- Record StrictDoc as the first provisional traceability candidate, not an adopted dependency. Its [minimal experiment](https://github.com/rfranr/beyond-codegen-framework/blob/a223d425b954d7372ad39427d4a3d3b26e2e60a3/experiments/strictdoc.md) reported direct bidirectional Markdown-to-Quint range links; model changes were not detected as impact warnings, and semantic consistency was not established.
- Retain the [OpenFastTrace evaluation](https://github.com/rfranr/micro-social/blob/fae3467aecfc5e315729cd2cff74c78c240b214f/experiments/openfasttrace/RESULTS.md) as evidence; its stock CLI did not import Quint and same-revision edits were not detected. Do not extend it at this stage.
- For the next functional slice, start with a lightweight DSL or equivalent structured representation, develop domain models alongside it, derive tests, and introduce formal models only where justified. Quint was used to test traceability, not selected as the functional DSL.
- Keep change detection and impact review separate from navigation if needed; Git-based comparison is a candidate complement. No new tool, DSL, architecture, detailed readiness gate or automatic consistency mechanism is adopted.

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
