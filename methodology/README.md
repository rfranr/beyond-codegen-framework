# Methodology

This directory defines the reusable top-down software development methodology, independent of a particular product, language or tool.

## Working principles

- Functional definition comes before implementation.
- Represent required behavior in a structured specification (DSL or equivalent) that is explicitly traceable to natural-language functional requirements.
- Develop domain models and structured specifications in an iterative, mutually informing manner.
- Derive verification artifacts from the structured specification; use formal specifications when justified, not as a mandatory step.
- Reach an agreed degree of problem modeling before implementation.
- Keep technical verification and conformance evidence independent of implementation claims where possible.
- Evolve functionality by changing the functional definition and consistently updating all affected artifacts.
- Maintain bidirectional traceability across artifacts and preserve change history.
- Keep the framework independent of specific languages, models, tools and architectural patterns.

## Scope boundary

Business and product discovery are external to this methodology. Business rules and functional requirements are inputs to development; assessing whether a market opportunity exists is not part of this framework.

## Framework evolution

The framework itself is experimental. A proposed methodology change should identify its motivation, affected activities, experiment evidence, expected benefit and risks. Record approval and update the changelog when adopted. Retrospectives are a maintenance practice, not a development phase.

## Open research topics

Functional analysis, domain modeling, DSL design, specification traceability, test derivation, formal methods, conformance verification and incremental change-impact analysis. Investigate candidate methods without mandating them in advance.
