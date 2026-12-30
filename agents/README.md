# Agents — operational entry point

Use this document to execute one bounded functional iteration at the specified framework revision. It is tool-, model- and IDE-independent; no skill installation is required. The [methodology](../methodology/README.md) is authoritative; consult its relevant sections only when clarification is needed.

## Invocation

Specify the project, requirement ID(s), bounded objective, framework revision and work branch/base. Project instructions supply existing tooling and commands. Reuse an available framework checkout or read this file at the requested revision; do not clone or search for the entire repository when the file is already accessible. If the requested revision cannot be accessed, ask instead of claiming conformance.

When the project and framework checkout are already available, a minimal invocation is enough (example from the project directory):

```text
Implement RF-006.
Follow ../beyond-codegen-framework/agents/README.md.
Create feature/social-space-participation from latest main.
```

Use the agreed local framework revision; specify it explicitly if the checkout is not controlled. Add only slice-specific constraints when needed.

## Functional iteration

1. **Review:** check the project instructions, Git state and authoritative requirement; follow directly relevant rules, decisions, open questions, structured specifications, models and tests. Assess existing behavior before changing code. Scope the change and identify impacted artifacts.
2. **Approval:** stop for human approval of material ambiguities, missing semantics, contract boundaries or scope expansion. Reuse recorded approvals; unrelated open questions do not block progress. Record decisions in existing authoritative artifacts.
3. **Model and specify:** refine the functional definition, structured specification and domain model together. Keep bidirectional traceability. Reuse existing representations and conventions; do not add a DSL, dependency, architecture or formal technique without approval.
4. **Derive verification:** cover applicable valid, invalid and boundary cases, preconditions and their identified guarantors, postconditions, invariants and preservation on rejection. Agree material exclusions explicitly. Unverified caller obligations are limitations, not enforced behavior. Derive executable acceptance checks from the agreed specification.
5. **Implement and verify:** implement only missing behavior. Verify actual implementation outcomes, including agreed rejection and preservation; synthetic predicate fixtures alone are insufficient. Preserve unrelated behavior and run regressions. Use optional formal verification only when justified and approved. These activities can overlap and feed back into earlier ones.
6. **Record and deliver:** update bidirectional links and the authoritative Implementation field (Pending, Partial, Implemented) based on evidence; preserve functional approval. Implemented requires all accepted behavior and applicable passing acceptance checks. Report exact commands, results, limitations, unverified assumptions and unresolved questions. Commit incrementally and push the agreed branch; do not merge without explicit approval.

Details when needed: [behavioral coverage](../methodology/README.md#behavioral-coverage-and-contract-boundaries), [implementation status](../README.md#requirement-implementation-status), [activity guidance](../phases/).

## Documentation discipline

- Keep one authoritative source for each functional fact. Update existing requirements, decisions and domain contracts instead of duplicating them in narrative documentation. Use traceable cross-references; structured specifications and executable tests remain necessary when they add modeling or verification value.
- Preserve human-approved semantics, decisions, open questions, scope limitations and traceability. Record concise, verifiable acceptance evidence in existing artifacts; keep implementation history in Git rather than repeating it in reports.
- Before creating any additional narrative document (including reviews, plans, progress or implementation reports), identify its unique, durable information and why no existing artifact can hold it. Obtain explicit human approval before creating it. A request to implement a requirement alone is not that approval.
- This guard does not require separate approval for normal updates to existing authoritative artifacts or necessary structured specifications, models, code and tests within the agreed slice. Do not silently remove authoritative information or weaken acceptance checks to reduce documentation.
- Before delivery, review added or expanded documentation for redundancy. Remove only unnecessary material introduced in the current iteration; propose a separate cleanup for pre-existing documentation rather than expanding the functional scope.

## Context efficiency

Treat context efficiency as an operational quality concern, without weakening verification or hiding failures.

- Prefer a fresh agent session per bounded functional iteration. Resume the same slice after human approval using the agreed scope and recorded decisions; for independent audits or a new slice, prefer a fresh context and a concise handoff (revision, scope, approvals, affected files, checks and limits).
- Read this entry point once per iteration. Do not preload framework history, changelog, experiments, all phases or templates for product work. Follow relevant references on demand. Framework maintenance follows [AGENTS.md](../AGENTS.md).
- Read only necessary project files or sections. Use identifier- and path-scoped searches, targeted line ranges and explicit exclusions of generated artifacts, dependency directories and build output. Avoid rereading unchanged material already in context; reread changed or uncertain evidence as needed.
- Reuse existing tooling and modular verification. During development, run relevant focused checks where available; before completion run the applicable full project verification and regressions. Do not omit necessary negative, traceability or conformance checks to save tokens.
- Capture large command output locally; return exit status and concise test totals or relevant diagnostics, expanding the output when needed. Preserve failure exit codes and do not claim a pass based on a truncated or missing result. Avoid dumping successful logs, full generated HTML or unrelated diffs into the context.
- Prefer updating existing authoritative artifacts over creating review reports or duplicate specifications. Keep handoffs and final reports concise; preserve all required evidence and links.
- Where session metrics are available, record input, output, cached input, call count and maximum context separately for comparative experiments. Do not assume cached input equals uncached cost or quota usage. Do not add instrumentation solely for this purpose.

The context policy is a provisional operational improvement to be evaluated on subsequent functional iterations, not a new acceptance gate or a demonstrated quota reduction.

## Candidate roles

- Functional analysis assistant: helps clarify required behavior, identify ambiguities and document human-approved functional decisions.
- Specification assistant: maps the functional definition to a traceable DSL or equivalent representation.
- Domain modeling assistant: develops and reviews models in coordination with the structured specification.
- Verification assistant: derives tests and, where justified, optional formal verification artifacts from specifications.
- Implementation assistant: implements sufficiently modeled, approved behavior.
- Independent verifier: evaluates artifact consistency and implementation conformance without simply accepting implementation claims.
- Change-impact assistant: identifies artifacts affected by functional additions, modifications or removals and proposes consistent updates.

These are proposed responsibilities, not a mandated orchestration architecture. Roles may be performed by a human, an agent or a combination. Business research and commercial validation are outside the framework.

For each role, document allowed inputs and actions, outputs, traceability obligations, authority boundaries, independent checks and known failure modes. Log prompt/tool versions where they affect reproducibility.
