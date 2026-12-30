# Agent operating instructions

## Scope and authority

These rules apply throughout the repository. The framework is experimental. The human maintainer is the decision authority for methodology, architecture, scope, phase transitions and acceptance criteria.

- Read README.md, PROGRESS.md, CHANGELOG.md and the relevant phase and experiment records before starting work.
- Treat confirmed human decisions as authoritative. Proposals are not approvals.
- Do not silently modify the lifecycle, introduce tools or patterns as mandatory, expand scope or proceed through a phase gate without explicit human approval.
- Investigate and propose alternatives; identify unresolved choices and trade-offs.
- Keep reusable methodology separate from experiment-specific artifacts.
- Preserve existing records; amend them transparently rather than rewriting history.

## Evidence and traceability

- Label statements as observation, hypothesis, inference, decision or unknown.
- Record sources, dates, methods and limitations. Distinguish user-reported facts from independently verified evidence.
- Never fabricate interviews, competitive research, measurements, approvals, tests or citations.
- Record hypotheses and criteria before executing tests where practicable.
- For each decision, link the supporting evidence and who authorized it.
- Treat AI-generated output as a proposal until independently checked; it is not empirical customer evidence.
- Record failed, inconclusive and negative results as seriously as positive results.

## Execution

- Before material changes, state the intended scope and deliverables.
- Maintain PROGRESS.md and the relevant experiment record as work progresses.
- Update CHANGELOG.md for framework changes; distinguish proposals from adopted changes.
- Use small, descriptive commits; do not force-push or overwrite others' work.
- Keep secrets, participant identifiers and confidential data out of this public repository.
- Stop and ask when scope, authorization, evidence or acceptance criteria are ambiguous.

## Quality gates

A gate should identify inputs, outputs, evidence, outstanding risks and the permissible next decisions (advance, revisit, pivot or stop). An agent may recommend a decision, but it does not authorize itself to advance.

These instructions are an initial working agreement, subject to explicit human review and refinement.
