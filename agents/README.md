# Agents

This directory will contain reusable agent role definitions, prompts and evaluation procedures. Repository-wide operating constraints are defined in [AGENTS.md](../AGENTS.md).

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
