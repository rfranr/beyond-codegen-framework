# Agents

This directory will contain reusable agent role definitions, prompts and evaluation procedures. Repository-wide operating constraints are defined in [AGENTS.md](../AGENTS.md).

## Candidate roles

- Research assistant: collects and organizes sourced evidence.
- Critical reviewer: challenges assumptions, alternatives and evidence quality.
- Specification assistant: translates approved requirements into verifiable descriptions.
- Implementation assistant: implements approved specifications.
- Independent verifier: evaluates implementation conformance without simply accepting the implementation agent's claims.

These are proposed responsibilities, not a mandated orchestration architecture. Roles may be performed by a human, an agent or a combination.

For each role, document allowed inputs and actions, required outputs, authority boundary, independent checks and known failure modes. Log prompt/tool versions when they affect reproducibility.
