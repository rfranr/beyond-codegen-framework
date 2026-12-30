# StrictDoc minimal feasibility experiment

Evaluation only; framework v0.2 provisional, no adoption or methodology changes.
StrictDoc **0.33.1**, Python **3.14.4**, Linux; all three exports exited **0**.
Branches: `experiment/strictdoc`, independently based on `micro-social/main` (`94e0f99`) and framework `main` (`e1c1fe0`); no OpenFastTrace branch reused.
Fixture: [micro-social commit 6e919f76c795fc628ce409c1c3f288cd2ac9b019](https://github.com/rfranr/micro-social/commit/6e919f76c795fc628ce409c1c3f288cd2ac9b019), `experiments/strictdoc/` (3 files, 27 lines).
RN-009 is the accepted business rule in `requirements/business-rules.md`; the Quint fragment represents the existing DD-003 intersection policy in `domain/policies.md`.

## Reproduce
Run from the workspace containing `micro-social/`, checked out at the fixture commit. Installation and outputs stay temporary; no generated files are committed.
```sh
T=$(mktemp -d)
python3 -m venv --without-pip "$T/venv"
curl -fsSL https://bootstrap.pypa.io/get-pip.py -o "$T/get-pip.py"
"$T/venv/bin/python" "$T/get-pip.py"
"$T/venv/bin/pip" install strictdoc==0.33.1
export PATH="$T/venv/bin:$PATH" PYTHONDONTWRITEBYTECODE=1
cp -R micro-social/experiments/strictdoc "$T/old"
cp -R "$T/old" "$T/req"
cp -R "$T/old" "$T/model"
(cd "$T/old" && strictdoc export . --output-dir "$T/baseline" --no-parallelization)
```
In `$T/req/requirement.md`, replace `cannot exceed` with `may exceed`, retaining UID RN-009.
In `$T/model/capabilities.qnt`, replace `local.intersect(parentEffective)` with `local.union(parentEffective)`, retaining both annotations. Mutations are independent; leave all other content unchanged.
```sh
(cd "$T/req" && strictdoc export . --generate-diff-dirs "$T/old" . --output-dir "$T/req-output" --no-parallelization)
(cd "$T/model" && strictdoc export . --generate-diff-dirs "$T/old" . --output-dir "$T/model-output" --no-parallelization)
```
Inspect `$T/baseline/html/strictdoc/requirement.md.html`, its linked `_source_files/capabilities.qnt.html`, and each mutation output's `html/changelog.html`.

## Results
| Question | Result | Executed evidence |
| --- | --- | --- |
| 1. Identify Markdown requirement? | PASS | Export reads one Markdown document; generated requirement has UID/anchor RN-009 and the exact statement. |
| 2. Direct link to specific Quint fragment? | PASS | Generic parser reads `.qnt`; `@relation` range markers link RN-009 to lines 3–10, not just the file. No adapter or intermediate specification. |
| 3. Navigate both directions? | PASS | Generated requirement href targets `_source_files/capabilities.qnt.html#RN-009#3#10`; source-page backlink targets `strictdoc/requirement.md.html#RN-009`. Targets/range checked in exported HTML and native range-navigation JS; no browser click test. |
| 4. Requirement edit, unchanged ID? | PARTIAL | Changelog reports one modified requirement and highlights `cannot` → `may`; source link remains. No potentially inconsistent relationship warning. |
| 5. Quint edit, unchanged annotations? | FAIL | Export displays `union`, retains the same range link, but changelog reports zero modified nodes. No change/impact warning for the model. |

## Limitations and recommendation
Markdown input and Diff/Changelog are experimental. The required config enables source traceability/DIFF and includes `.qnt`; documented language-agnostic range parsing works, but does not recognize Quint functions or semantics.
A displayed textual diff is not a suspect-link/impact diagnosis, and neither is semantic consistency verification. Neither mutation produced a relationship-consistency diagnostic; semantic conformance remains unverified. Re-export alone is not baseline comparison.
The requirement change was visible in `changelog.html`; the side-by-side `diff.html` had empty document columns in these directory comparisons. Quint source changes were absent from the changelog.
Recommendation: **investigate further** for minimal Markdown ↔ Quint range navigation only; discard it as a standalone semantic-consistency or model-change-impact checker. No custom extensions or unsupported-feature workarounds were attempted.
References: [user guide](https://strictdoc.readthedocs.io/en/latest/strictdoc_01_user_guide.html), sections “Markdown support”, “Language-aware parsing of source code”, “Linking source code to requirements”, “Include/exclude source files paths”, “Diff/changelog screen”; `strictdoc export --help` documents `--generate-diff-dirs`.
