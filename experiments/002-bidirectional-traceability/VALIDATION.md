# Independent extraction reproduction — 2026-12-30

Input: micro-social evidence commit
`fae3467aecfc5e315729cd2cff74c78c240b214f` (published experimental branch).
No repository was cloned again. Commands executed from the sibling workspace:

```sh
mkdir -p /tmp/oft-reproduction
git -C micro-social archive fae3467aecfc5e315729cd2cff74c78c240b214f \
  experiments/openfasttrace | tar -xf - -C /tmp/oft-reproduction
cd /tmp/oft-reproduction/experiments/openfasttrace
python3 setup.py
npm ci --ignore-scripts
python3 run.py
cmp output/commands.json evidence/commands.json
cmp output/navigation.html evidence/navigation.html
cmp output/origins.xml evidence/origins.xml
```

Observed setup stdout:

```text
SHA256 OK: openfasttrace-4.10.0.jar
SHA256 OK: jre.tar.gz
Local tools ready. Install syntax-check dependencies with npm ci --ignore-scripts.
```

Observed npm stdout (blank lines omitted only here):

```text
added 81 packages, and audited 82 packages in 3s
4 packages are looking for funding
  run `npm fund` for details
1 high severity vulnerability
To address all issues, run:
  npm audit fix
Run `npm audit` for details.
```

Observed runner stdout:

```text
33 commands checked; observed limitations retained. See output/commands.json.
```

Every command completed successfully; all three `cmp` commands had no output and
exit 0. No pre-existing `.tools`, `node_modules`, output copies or Git checkout
metadata existed in the extraction. Installation fetched the pinned artifacts;
the runner does not rely on a Git repository, IDE, global Java or application code.
This reproduces the documented *limitations* as well as native supported behavior.
It is not a semantic-correctness or security assertion. The npm audit finding was
not suppressed or silently repaired. Original detailed audit and tool receipts
are pinned in micro-social's evidence directory.

The retained native HTML contains two upstream-generated trailing-space lines;
these were deliberately preserved verbatim rather than normalizing raw evidence.
Authored documentation/scripts are separately whitespace-checked. No default
branch was modified, no approved functional/methodology files were changed and
beyond-codegen remains read-only.
