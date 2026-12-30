# Beyond Codegen Framework

**Beyond generating code. Engineering the entire process.**

An experimental, evidence-driven framework for AI-assisted software engineering, from problem discovery to verified implementation.

## Purpose

This project investigates how humans and AI agents can jointly discover worthwhile problems, validate hypotheses, specify solutions, implement them and verify their outcomes. Generating code is only one part of that lifecycle.

The framework itself is an experiment: it must evolve from documented evidence and real use, not from assumptions or a desire to automate everything.

## Status

**v0.1 — provisional baseline.** The repository records proposed practices and experiments, not a proven methodology. A decision to stop a product experiment may be a successful outcome of the framework.

## Proposed lifecycle

| Phase | Purpose |
| --- | --- |
| 01. Problem discovery | Identify and characterize a problem without presupposing a solution. |
| 02. Market discovery | Investigate existing alternatives, unmet needs and relevant evidence. |
| 03. Hypothesis validation | Define falsifiable hypotheses and test them against observable evidence. |
| 04. Solution design | Compare candidate solutions against validated needs and constraints. |
| 05. Formal specification | Make requirements, domain behavior and relevant invariants verifiable. |
| 06. Implementation | Implement approved specifications with human oversight and agent assistance. |
| 07. Verification and validation | Verify conformance and validate usefulness with real evidence. |
| 08. Framework retrospective | Evaluate and refine the methodology itself. |

The lifecycle is iterative. A phase may be revisited, skipped with justification, or terminate an experiment. These phases and gates are proposals, not validated requirements.

## Repository organization

- [methodology/](methodology/): principles and methodology evolution.
- [phases/](phases/): reusable phase contracts and acceptance criteria.
- [templates/](templates/): reusable working artifacts.
- [agents/](agents/): agent roles and operating constraints.
- [metrics/](metrics/): measurable outcomes and process efficiency.
- [experiments/](experiments/): concrete applications and evidence.
- [AGENTS.md](AGENTS.md): repository-wide agent instructions.
- [PROGRESS.md](PROGRESS.md): progress and decision log.
- [CHANGELOG.md](CHANGELOG.md): framework changes.

## First experiment

[Experiment 001 — Social Microcommunities](experiments/001-social-microcommunities/): investigate whether communities organized around real-world events address an unmet need. The product concept is not yet validated.

## Related project

[beyond-codegen](https://github.com/rfranr/beyond-codegen) investigates specification-driven implementation and independent conformance verification. This framework extends the investigation upstream to problem and solution discovery and downstream to real-world validation.

## Working principles

- Evidence before conclusions; requirements before implementation.
- Distinguish observation, hypothesis, inference and decision.
- Record human approvals and agent contributions.
- Prefer reproducible experiments and independent validation.
- Do not confuse AI-generated opinions with customer evidence.
- Document rejected hypotheses, uncertainty and failed experiments.
