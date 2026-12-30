# Metrics

Evaluate the framework as well as the product. Candidate measures below have not yet been validated; define collection methods, baselines and thresholds with the human maintainer before use.

| Measure | Candidate definition |
| --- | --- |
| Elapsed time | Calendar time from task start to recorded decision. |
| Human effort | Human time spent researching, reviewing, correcting and deciding. |
| Agent effort | Tool usage, token or monetary cost when observable. |
| Evidence coverage | Supported material claims divided by material claims assessed; report sample size and evidence criteria. |
| Rework | Time or artifacts revised after review; record reason. |
| Hypothesis outcomes | Counts of supported, rejected and inconclusive hypotheses. |
| Traceability | Share of sampled decisions linked to evidence and approval. |
| Verification | Passed checks divided by applicable checks; report what was tested and what remains untested. |

Avoid treating proxy metrics or volume of generated artifacts as success. Measure downstream usefulness and error rates where possible. Record missing observations as unknown, not zero. Product-specific metrics belong in the relevant experiment.
