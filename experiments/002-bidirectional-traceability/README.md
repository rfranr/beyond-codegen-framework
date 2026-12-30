# Experiment 002 — Bidirectional traceability with OpenFastTrace

**Status:** Executed; evidence recorded, technology decision reserved to maintainer.
**Framework:** v0.2 provisional. **Date:** 2026-12-30.
**Recommendation:** **Investigate further; do not adopt or extend yet.**
No methodology, DSL, architecture, application implementation or functional baseline
is adopted or changed by this experiment.

## Scope, baselines and authority

Evaluate the relationship between natural-language functional definition and
structured specifications/domain models in the existing iterative, top-down flow.
This is a reusable tooling evaluation using a narrow slice of
[Experiment 001](../001-social-microcommunities/), not an implementation milestone.

| Repository | Baseline SHA (remote default `main`) | Experimental branch |
|---|---|---|
| beyond-codegen-framework | `e1c1fe051cc079e6ba12de08b0be21feedff60fe` | `experiment/bidirectional-traceability` |
| micro-social | `94e0f998ca3de3f300a056b5636c6b7f05609b5f` | `experiment/openfasttrace` |
| beyond-codegen (read-only context) | `4fec99be9cc0cedfd77560a2e4bd597e5822f281` | No change |

Initial working trees were clean; `ls-remote --symref` confirmed local and remote
baselines/default branches and absence of the requested experiment names. Branches
were created without resets/overwrites. No changes were made to beyond-codegen.
Git had no author identity; commits use command-scoped
`Coding Agent <coding-agent@localhost>`, not a maintainer identity or global setting.
Branches are published without merging or force-pushing; default branches remain
outside the experiment.

### Concrete evidence references (immutable)

- [micro-social experiment branch](https://github.com/rfranr/micro-social/tree/experiment/openfasttrace/experiments/openfasttrace).
- Fixture/runner commit: **`aee29070df825fd3fdcaf86c5016e1dcf8fa75a2`**.
- Evidence/results commit: **`fae3467aecfc5e315729cd2cff74c78c240b214f`**.
- [Installation/execution instructions](https://github.com/rfranr/micro-social/blob/fae3467aecfc5e315729cd2cff74c78c240b214f/experiments/openfasttrace/README.md).
- [Per-test results, exact mutations and limits](https://github.com/rfranr/micro-social/blob/fae3467aecfc5e315729cd2cff74c78c240b214f/experiments/openfasttrace/RESULTS.md).
- [33 CLI command receipts: exact arguments/exits/stdout/stderr](https://github.com/rfranr/micro-social/blob/fae3467aecfc5e315729cd2cff74c78c240b214f/experiments/openfasttrace/evidence/commands.json).
- [Setup and audit receipts](https://github.com/rfranr/micro-social/blob/fae3467aecfc5e315729cd2cff74c78c240b214f/experiments/openfasttrace/evidence/setup-commands.json),
  [native reports and origins](https://github.com/rfranr/micro-social/tree/fae3467aecfc5e315729cd2cff74c78c240b214f/experiments/openfasttrace/evidence).

Concrete inputs: RF-014, RN-009, RN-010, RN-012 and accepted DD-003, read alongside
functional/rules/scenarios, domain policies and conceptual hierarchy. The fixture
copies only the selected accepted statements into an isolated Markdown input;
it is not a competing production definition or an intermediate mapping document.
Gherkin scenarios and the Quint fragment carry direct annotations. Existing
functional IDs are retained; OFT revisions are experimental metadata. DD-003 is
source provenance, not another duplicated specification layer.

The Quint fragment uses the already accepted intersection formula and a subset
predicate. It is not a full transition model or proof of suspension. The Gherkin
examples describe existing accepted suspension/restoration, not new requirements.
OQ-005 (first-time unavailable selections, in-flight work/dependencies) and all
unrelated open questions remain open and do not block this experiment.

## Objectives and evaluation criteria

Three capabilities must be assessed separately:

1. **Bidirectional traceability:** identifiable elements, explicit many-to-many
   relationships, source locations and traversable links in both directions.
2. **Change impact:** identify candidate related artifacts after changes from
   either side; distinguish content comparison, revision alerts, broken references,
   coverage gaps and indirect graph effects.
3. **Consistency management:** determine whether OFT detects representation
   disagreement, rather than assuming valid links establish semantic equivalence.

Pass criteria concern demonstrated tool behavior, not an effort to force every
case to pass. Use native CLI/import mechanisms before custom development; no
plugins/adapters, alternative engine, application features, IDE dependency or
hand-maintained intermediate mapping. Mutate copies only. Record unsupported cases,
negative results and exact commands. Distinguish tool-level validation from human
semantic review and any separate formal or implementation conformance checks.
Completion means all TC-01–12 have reproducible outcomes and limitations, not that
the tool satisfies every capability.

## Execution and actual results

Tested **OFT 4.10.0**, Java **21.0.6+7** (Zulu21.40+17), Python **3.14.4**,
Node **24.16.0**, npm **11.13.0**, Git **2.53.0**, Quint **0.35.1**,
Gherkin **43.1.2**, Cucumber messages **35.0.0**, on Linux x86_64.
The npm lockfile pins the full syntax-tool dependency tree. Checksummed local
installation needs no root. No claim is made that OFT 4.10.0 was the latest release:
GitHub release API access returned 403; the exact Maven artifact/tagged docs were used.

`python3 run.py` completed all 33 expected command outcomes, including negative
exits. A repeated run reproduced command receipts, HTML and XML byte-for-byte.
An independent fresh `git archive` extraction of the evidence commit (not another
clone), fresh setup downloads and `npm ci --ignore-scripts` also reproduced all 33
outcomes and byte-identical receipts/HTML/XML; see [VALIDATION.md](VALIDATION.md).
The ordinary native profile **fails**: 7 imported items, **3 direct + 1 transitive
coverage defects**, because the annotated `.qnt` file imports zero items. A separately
labelled `-a req,rule,scn` subset **passes**: 7 imported items. This filter also
removes `mdl` coverage needs; its success is not full-scope validation.

### Results matrix

PASS = demonstrated for imported artifacts; PARTIAL = useful but incomplete;
FAIL = requested behavior absent for supported artifacts; UNSUPPORTED = relevant
representation not imported. The concrete results contain a per-test breakdown
of automatic content detection, manual revisions, broken references, missing
traceability, direct/indirect impact, semantic verification and unsupported behavior.

| ID | Case | Result | Observed behavior / boundary |
|---|---|---|---|
| TC-01 | Requirement → specification/model | PARTIAL | CLI incoming coverage + reciprocal HTML links and source lines work for Gherkin; no Quint element |
| TC-02 | Specification/model → requirement | PARTIAL | Native `covers`, HTML reverse links and origin XML work; no Quint reverse links |
| TC-03 | Requirement content edit, same ID/revision | FAIL | Contradictory RF-014 content still returns exit 0 in subset; no change alarm |
| TC-04 | Requirement edit + revision increment | PARTIAL | Exit 1; outdated/orphaned links, 4 direct defects; scenarios remain locally `ok`, no complete downstream impact set |
| TC-05 | Model edit, same ID/revision | UNSUPPORTED | Intersection→union typechecks; OFT reports identical to baseline, model absent |
| TC-06 | Model edit + revision increment | UNSUPPORTED | Named Quint tag rev 2 ignored; native Gherkin revision control imports rev 2, showing representation distinction |
| TC-07 | Independent edits to both representations | FAIL | Requirement, Quint and contrary Gherkin result edits without rev bumps create no new alarm; no semantic conflict check |
| TC-08 | Remove referenced requirement | PASS | Exit 1; 3 orphaned rule references; scenarios remain locally `ok` |
| TC-09 | Add specification without functional origin | FAIL | Identified unlinked scenario accepted, exit 0/8 items; further unannotated scenario invisible |
| TC-10 | Move/rename preserving identities | PARTIAL | Supported graph unchanged and exported origins update; Quint still unobservable |
| TC-11 | Many-to-many relationships | PARTIAL | Multiple scenario/rule links in both directions; intended Quint relationships absent |
| TC-12 | Indirect/transitive impact | PARTIAL | RN-009 rev bump gives 3 direct defects + transitive RF-014 defect; recursive coverage health, not general change-impact closure |

### Three different guarantees

**Traceability** is a graph assertion: an author says this identifiable item covers
that revision, and required coverage types exist. OFT usefully validates and reports
that graph. One stored direction suffices for navigation in both directions.

**Change detection** needs a before/after comparison. OFT in this experiment reads
current files and revision strings, not Git history or stored content fingerprints.
Changed descriptions appear in reports, but no automatic change diagnosis follows.
Revision increments are manual assertions, not discovered edits. Broken ID/revision
links identify review candidates but do not say what content changed or whether
those changes matter. TC-04/08 also show that all affected descendants are not
necessarily labelled defective. TC-12 propagates *coverage health* upward through
the requested coverage chain, not arbitrary dependencies or semantic influence.

**Semantic consistency** is stronger: linked artifacts agree about behavior and
correctly express the approved meaning. None of the 12 cases verified this with OFT.
Contrary text/steps can remain trace-valid. Gherkin syntax parsing and Quint
typechecking were executed separately; no step implementations, invariant proofs,
model checking or application conformance were performed. The pure subset predicate
is a candidate model statement, not an established universal theorem. Successful
traceability is therefore never proof of semantic correctness or implementation
readiness. Human review remains necessary; optional formal methods need separate
justification and agreement in the affected functional scope.

## Native support, DSL and IDE independence

- Markdown is native. Gherkin supports identifiable scenarios, descriptions and
  coverage directives natively in this tested version, without a plugin.
- Generic named coverage tags are available, but not every suffix is accepted.
  The `.qnt` file with a valid full tag converts to an empty specification document
  with exit 0 and no diagnostic. The full coverage profile, not import exit alone,
  exposed the missing representation. No native Quint semantic parsing is claimed.
- Inspected `TagImporterFactory` and CLI `AbstractCommand` at tag 4.10.0: `.qnt`
  is absent from default extensions; stock CLI builds input/filter settings only.
  The Java API has configurable path matchers via `ImportSettings.pathConfigs`.
  That is a plausible existing library mechanism, **not an executed solution**.
  No stock-CLI extension configuration was found; no API wrapper, plugin, suffix
  disguise, exported model proxy or duplicate model document was built.
- Thus the trace-graph concept is language-neutral, but stock import compatibility
  is **not DSL-independent in practice**. Model identity/revision support via
  generic comments requires verified importer acceptance, not just syntax in a file.
- Core demonstrated use is **IDE-independent**: CLI plain/HTML reports and native
  export supply IDs, inverse relationships and source path/line locations. HTML
  internal links are structurally checked. External editor jump-to-source and
  actual IDE/LSP integrations were not tested. Optional consumers may use exported
  trace data but must not be required for the methodology.

## Documentation conventions required for meaningful use

These are experiment findings/proposals, **not amendments to the framework**:

1. Preserve stable functional IDs inside the tool's `type~name~revision` identity;
   keep baseline authority/approval distinct from experiment metadata and Git commits.
2. Give every intended specification/model element a discoverable identity; record
   direct, revision-qualified origins in the original artifact, not a duplicate map.
   Native OFT does not ensure every new element has an origin (TC-09).
3. Declare needed coverage types deliberately. Record the exact input scope and
   filters with each result: omitted types also remove obligations. Count expected
   imported elements; a successful empty import is not success of traceability.
4. Adopt an explicit human revision/review convention if relying on stale-link
   checks. Rev increments must be followed by review of related content, not simply
   mechanically updating every link until the report turns green.
5. Keep generated reports and mutation copies out of authoritative input scans.
   Store reproducible versioned evidence separately; retain original baseline links.
6. Record missing/unsupported importers, source moves, decisions/open questions and
   semantic-review evidence separately from coverage validity. OFT's exported
   default `approved` status is not a human approval record.

## Trade-offs and limitations

**Useful native value:** explicit graph validation; readable inverse relationships;
many-to-many links; origin paths/lines; stale revision/orphan diagnostics; recursive
coverage health; self-contained HTML and CLI suitable for review/automation.
No database, IDE or implementation language is required for these features.

**Costs/risks:** OFT syntax and manual revision discipline; Java distribution and
versioned importer compatibility; gaps hidden by filters or unannotated elements;
unlinked roots permitted; no content-based change detection, semantic agreement
check or general bidirectional downstream impact command demonstrated. One valid
link cannot establish completeness of a model or scenario. Small scope is not
performance/usability evidence at scale. No concurrency/merge-conflict behavior,
cross-repository graph aggregation or arbitrary `Depends` graph behavior was tested.

Operational observations: help advertises lowercase color options but the actual
CLI requires `BLACK_AND_WHITE`; the failed lowercase probe is retained. The
syntax-check npm toolchain reports **one high transitive `tar` vulnerability**;
audit receipt is retained, no silent override or untrusted archive/backend fetch is
used. Java is a reproducibility pin, not a secure-production runtime recommendation.
These tooling risks need reassessment before wider use. Native SpecObject export
was useful evidence, but upstream 4.10.0 lifecycle docs plan deprecation/removal;
its successor was not tested. No adoption should depend on assuming that format
will remain unchanged.

## Conceptual comparison with a minimal alternative

No alternative engine or executable fingerprint framework was developed.

| Capability / cost | Observed OFT | Stable IDs + explicit links + fingerprints + Git + small validator (conceptual) |
|---|---|---|
| Bidirectional graph | Native text/HTML and origins; no inverse-link duplication | Reverse index and reports must be written/maintained |
| Missing/broken links, many-to-many | Native revisions, type coverage, orphan diagnostics | Basic membership/link checks are small; coverage schema and diagnostics still require design |
| Same-ID content changes | No automatic diagnosis observed | Stored fingerprints compared across commits can flag byte/content changes; defining meaningful element boundaries/canonicalization adds work |
| Revision discipline | Explicit manual revisions and stale edges | Can use revisions or Git commits; baseline/reference semantics must still be defined |
| Indirect review candidates | Recursive coverage defects; not a complete impact closure | Graph traversal can enumerate reachable candidates if specified; no semantic impact guarantee |
| New item with no functional origin | Not enforced in tested configuration | A narrowly specified origin policy could enforce this structurally; policy exceptions need agreement |
| Quint/direct format support | Stock CLI ignores `.qnt`; API matcher path not executed | Plain-comment scanning could avoid suffix whitelist, but element extraction and language edge cases create maintenance costs |
| Semantic consistency | Not provided | Fingerprints and Git also cannot establish meaning/equivalence |
| Dependencies and maintenance | Mature native reporting/validation, Java + conventions and importer compatibility | Potentially less tooling for tiny scope; local validator ownership, tests and report design can grow into a framework |

OFT demonstrates more ready-made coverage validation/reporting than a bare ID/link
check. That is a real benefit, especially for larger graphs, but no cost savings
or scale threshold were measured. It does **not** eliminate the need for content
change evidence or semantic review, and it does not meet the direct Quint criterion
through the tested stock CLI. For this narrow scope the evidence does not yet
justify a new mandatory tool over the minimal conceptual approach. Conversely,
fingerprints alone do not replace OFT's rich graph diagnostics and do not solve
semantic consistency. Do not build an alternative framework simply to force a win.

## Recommendation, decision boundary and follow-up

**Investigate further**, with bounded questions and human approval before custom
extensions. Do not adopt OFT as the framework's consistency manager; do not discard
its useful coverage-reporting capability on the basis of missing semantic analysis
it does not claim to perform. Do not develop an adapter now.

Potential next experiments (proposals, not approved work):

1. Ask upstream whether maintained stock-CLI configuration can include `.qnt` using
   the existing generic importer. If only Java API integration is possible, estimate
   the wrapper's cost and seek approval before implementation; test named element
   revisions and many-to-many links without duplicating models.
2. Determine how to enforce functional origins without a custom framework, including
   legitimate root/decision nodes and unannotated new elements. A report that silently
   permits accidental roots is not sufficient for the desired discipline.
3. Evaluate whether Git review plus existing fingerprint facilities can complement
   OFT without a bespoke engine. Specify element granularity, nonsemantic edits,
   simultaneous changes and review acknowledgements before any tiny proof.
4. Test complete candidate-impact navigation in both directions separately from
   recursive coverage health; cover multiple levels, deletions and independent edits.
5. Reassess maintained runtime/dependency versions and native interchange format;
   evaluate larger real graphs, cross-repository baselines, merge behavior and human
   review effort. No performance/productivity conclusions yet.
6. Separately evaluate semantic consistency checks appropriate to this accepted
   scope. A stronger temporal model, semantic review or formal checks would need
   their own criteria and must not silently settle OQ-005 or imply application proof.

Maintainer decision remains open: are native reports/coverage diagnostics useful
enough to justify importer/revision conventions, and what independent change/review
mechanism is acceptable? This record provides evidence, not adoption authority.

## Upstream references inspected

All are pinned to the tested tag rather than relying on current upstream behavior:

- [Input formats / Gherkin / generic tags](https://github.com/itsallcode/openfasttrace/blob/4.10.0/doc/user_guide/reference/input_format_support.md).
- [Markdown IDs, Covers, Needs and Depends](https://github.com/itsallcode/openfasttrace/blob/4.10.0/doc/user_guide/use_cases/writing_a_specification.md).
- [Direct/transitive defects and link states](https://github.com/itsallcode/openfasttrace/blob/4.10.0/doc/user_guide/use_cases/understanding_and_fixing_broken_requirement_branches.md).
- [TagImporterFactory suffix/config selection](https://github.com/itsallcode/openfasttrace/blob/4.10.0/importer/tag/src/main/java/org/itsallcode/openfasttrace/importer/tag/TagImporterFactory.java).
- [CLI import settings](https://github.com/itsallcode/openfasttrace/blob/4.10.0/core/src/main/java/org/itsallcode/openfasttrace/core/cli/commands/AbstractCommand.java)
  and [API configuration](https://github.com/itsallcode/openfasttrace/blob/4.10.0/doc/user_guide/oft_api/using_oft_from_java.md).
- [Lifecycle / planned deprecations](https://github.com/itsallcode/openfasttrace/blob/4.10.0/doc/user_guide/product_lifecycle/product_lifecycle.md).
