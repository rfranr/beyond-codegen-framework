# Metrics

Evaluate the top-down development process and its ability to maintain functional conformance during evolution. Candidate measures below have not yet been validated; agree on definitions, baselines and thresholds with the human maintainer before use.

| Measure | Candidate definition |
| --- | --- |
| Functional-to-specification coverage | Share of in-scope functional requirements linked to structured specification elements. |
| Reverse traceability | Share of sampled specification elements justified by functional requirements; record exceptions. |
| Verification coverage | Share of applicable specification elements linked to relevant tests or justified formal verification artifacts. |
| Conformance | Report checks passed, failed, inconclusive or not executed, and the behavior they cover. |
| Change-impact completeness | Share of identified affected artifacts updated or explicitly justified after a functional change; independently review missing impacts. |
| Consistency defects | Observed contradictions, orphaned artifacts, stale links and unmodeled implementation behavior. |
| Rework | Time or artifacts revised after review; record reason. |
| Human effort | Human time spent defining, reviewing, correcting and deciding. |
| Agent effort | Tool usage, token or monetary cost when observable. |
| Elapsed time | Calendar time from task start to recorded outcome. |

Report sample sizes, measurement definitions and limitations. High link coverage does not prove semantic correctness; passing tests does not establish requirements completeness. Unknown observations must not be recorded as zero. Business viability and market metrics are outside scope.
