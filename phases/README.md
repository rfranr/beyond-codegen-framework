# Phases

This directory will contain reusable phase contracts. The lifecycle in v0.1 is a hypothesis; phase ordering and transitions should be refined through experiments.

| ID | Phase | Proposed outcome |
| --- | --- | --- |
| 01 | Problem discovery | A bounded, evidence-aware problem statement. |
| 02 | Market discovery | A sourced map of alternatives and unmet needs. |
| 03 | Hypothesis validation | Test results and an explicit advance/pivot/stop decision. |
| 04 | Solution design | Compared solution candidates and a justified selection. |
| 05 | Formal specification | Verifiable requirements, behaviors and relevant invariants. |
| 06 | Implementation | A traceable implementation of approved requirements. |
| 07 | Verification and validation | Technical conformance and real-world usefulness evidence. |
| 08 | Framework retrospective | Lessons and proposed methodology changes. |

## Phase contract

Each future phase definition should specify purpose, prerequisites, inputs, activities, human/agent responsibilities, outputs, evidence requirements, exit criteria, failure conditions and allowable transitions. Exit criteria must be agreed before they are used as a gate.

Phases may be iterated, and a phase may be skipped only with a documented reason. No transition is automatic solely because an agent produced an artifact.
