# Repo Health Template — Audit-Grade Civic Data Repositories

**Version:** 1.0 (template) · **Research date:** 2026-12-09 · **Citation style:** bracketed numbers `[n]` refer to the numbered References section at the end.

---

## 1. Purpose

This template scores the health of a repository that publishes **civic and public-finance analytics** to an *audit-grade* standard. It is meant for repositories with this general shape:

- a Python (and/or SQL/DuckDB) ETL pipeline that ingests public open data,
- reference CSVs or seed tables committed to the repo,
- statistical or ML models documented with model cards,
- a GitHub Actions CI/CD pipeline,
- a public dashboard (for example GitHub Pages).

"Audit-grade" means that a skeptical third party (journalist, auditor, inspector general, opposing counsel, academic referee) can (a) trace every published number back to a named public source, (b) re-run the pipeline and get the same number, and (c) verify that the code, data, and build process were not tampered with. Every criterion below is tied to a published external standard, so a score can be defended by citing the standard rather than the auditor's opinion.

The template is repository-agnostic. Replace `<placeholders>` with the repo's real paths.

## 2. How to use

1. **Scope it.** Record the repo URL, commit SHA audited, date, and auditor in the scoring sheet (Section 5). Always audit a specific commit SHA, never a moving branch name.
2. **Collect evidence first, score second.** For each dimension, run the "Evidence to collect" commands and save outputs (or links to them) in an `evidence/` folder outside the repo or in the audit ticket. A score without evidence is recorded as 1.
3. **Score each dimension 1–5** using the generic scale (Section 3) *and* the dimension-specific anchors. If the anchors conflict, the dimension-specific anchor wins. Do not use half points. When the evidence sits between two levels, take the lower one.
4. **Compute the weighted score:** `Weighted = Weight × Score / 5`. The sum of the Weighted column is the repo's health index out of 100.
5. **Gate rule (recommended).** A repo cannot be called "audit-grade" if *any* of Dimensions 4 (Source fidelity), 7 (Reproducibility), or 9 (Supply-chain & security) scores below 3, whatever the total.
6. **Fill in the Accuracy-audit matrix** (Section 6) for a sample of published figures, and the **Gap-analysis matrix** (Section 7) for every criterion not fully met.
7. **Re-audit** at every tagged release, or quarterly, whichever comes first. Keep prior sheets so trends are visible (CHAOSS metrics are most informative as trends over time [11]).

### Suggested interpretation bands

| Health index | Interpretation |
|---|---|
| 85–100 | Audit-grade: externally verifiable, suitable for citation in official or legal contexts |
| 70–84 | Production-grade: reliable, with gaps that need documented mitigations |
| 50–69 | Developing: usable with caveats, so publish limitations prominently |
| < 50 | Prototype: not suitable for public-accountability claims |

## 3. Scoring scale (generic anchors)

| Score | Label | Generic anchor |
|---|---|---|
| **1** | Absent | The practice or artifact does not exist, or exists only as intent (a TODO, a promise in an issue). No evidence. |
| **2** | Ad hoc | The artifact exists in some form but is incomplete, stale, or dependent on one person. It is applied sometimes, and nothing checks it. |
| **3** | Present but inconsistent | The artifact exists and is mostly complete. It is applied in most but not all places (some workflows, tables, or models are missed), or it drifts from reality. Compliance is manual. |
| **4** | Consistent and enforced | The practice is applied everywhere in scope, and a machine gate enforces it (CI check, branch rule, schema validation, required review). Violations block merge or release. |
| **5** | Enforced, measured, externally verifiable | Everything in 4, plus the practice is **measured over time** (metrics, dashboards, trend reports) **and** a third party can verify it **without trusting the maintainers** (public badge, signed attestation, published checksums, independent re-run, Scorecard result). |

---

## 4. Dimensions (10, weights sum to 100%)

| # | Dimension | Weight |
|---|---|---|
| 1 | Community health & governance | 8% |
| 2 | Documentation architecture & currency | 10% |
| 3 | Versioning, release & changelog | 7% |
| 4 | Source fidelity & data provenance | 14% |
| 5 | Data governance & data dictionary | 10% |
| 6 | Statistical/ML validation & model documentation | 12% |
| 7 | Reproducibility & environment pinning | 10% |
| 8 | CI/CD, testing & quality gates | 12% |
| 9 | Supply-chain & security | 10% |
| 10 | Change management (PRs, branches, reviews) | 7% |
| | **Total** | **100%** |

**Weighting rationale:** For a civic data repository, the main risk is publishing a *wrong or untraceable number* (Dimensions 4, 5, 6, 8 together make up 48%). Integrity and reproducibility come next (7, 9: 20%). Community and process hygiene (1, 2, 3, 10: 32%) support all of these. Adjust the weights only with a written justification, and keep the total at 100.

---

### Dimension 1 — Community health & governance (Weight 8%)

**Intent:** Outsiders can tell who runs the project, how to contribute, how to report problems (including security and data-error problems), and under what terms they can reuse it.

**Criteria checklist**

- [ ] 1.1 `README` states purpose, scope, audience, data sources, and the dashboard URL [1][2].
- [ ] 1.2 `LICENSE` is present in the repo itself, and separately covers code and data/content if they differ. GitHub notes that a license cannot be supplied as an org-wide default and must live in each repository [1]. The OpenSSF Best Practices passing level and the Scorecard `License` check both expect a declared license [7][8].
- [ ] 1.3 `CONTRIBUTING` explains the dev setup, test commands, PR expectations, and how to report a data error [1].
- [ ] 1.4 `CODE_OF_CONDUCT` "defines standards for how to engage in a community" [1].
- [ ] 1.5 `SECURITY.md` is in the root, `docs/`, or `.github/` and gives private vulnerability-reporting instructions [6]. Scorecard `Security-Policy` check [7].
- [ ] 1.6 `SUPPORT` file "lets people know about ways to get help" [1].
- [ ] 1.7 `GOVERNANCE` file describes "project roles and how decisions are made" [1], including who signs off on methodology changes.
- [ ] 1.8 `FUNDING.yml` if the project accepts sponsorship (displays a sponsor button) [1]. Mark N/A if no funding is accepted. For civic work, disclose funders in the README regardless.
- [ ] 1.9 Issue templates/forms in `.github/ISSUE_TEMPLATE/` (at least: bug, **data-error report**, feature) and a PR template [4].
- [ ] 1.10 `CODEOWNERS` in `.github/`, root, or `docs/`, with an owner defined for the CODEOWNERS file itself and for `.github/workflows/` [5].
- [ ] 1.11 The GitHub Community Standards checklist / community profile API `health_percentage` is 100 [2][3].
- [ ] 1.12 Responsiveness is tracked: CHAOSS *Time to First Response* on issues and PRs [11].

**Evidence to collect**

```bash
ls -1 README* LICENSE* CONTRIBUTING* CODE_OF_CONDUCT* SECURITY* SUPPORT* GOVERNANCE* \
      .github/{SECURITY,SUPPORT,CONTRIBUTING,CODE_OF_CONDUCT,GOVERNANCE,FUNDING}* \
      .github/CODEOWNERS .github/ISSUE_TEMPLATE/ .github/pull_request_template* docs/ 2>/dev/null
gh api repos/<owner>/<repo>/community/profile --jq '{health_percentage, files}'
gh api repos/<owner>/<repo>/codeowners/errors
# Median time to first response, last 90 days (issues + PRs):
gh issue list --state all --limit 200 --json number,createdAt,comments
gh pr list --state all --limit 200 --json number,createdAt,reviews,comments
```

**Anchors**

| 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|
| No README or license | README + license only | Most health files present; some are boilerplate or stale; no CODEOWNERS or no data-error template | All files from 1.1–1.10 present and specific to the project; CODEOWNERS enforced through branch rules; health_percentage = 100 | Everything in 4, plus time-to-first-response is measured and published, governance decisions are logged publicly, and the Scorecard Security-Policy/License checks score 10/10 |

---

### Dimension 2 — Documentation architecture & currency (Weight 10%)

**Intent:** Documentation is organized by user need and kept in step with the code and data.

**Criteria checklist**

- [ ] 2.1 Docs are organized into Diátaxis's four kinds: **tutorials, how-to guides, reference, explanation** [19][20]. Map these for a civic repo as follows: Tutorial = "reproduce the dashboard from scratch". How-to = "add a new fiscal year" or "add a new source". Reference = data dictionary, CLI, schemas. Explanation = methodology and its limits.
- [ ] 2.2 Tutorials are kept separate from explanation (Diátaxis warns against overloading tutorials with explanation) [20].
- [ ] 2.3 A methodology/explanation document covers every derived metric shown on the dashboard, including formulas, inclusions and exclusions, and known limitations.
- [ ] 2.4 Reference docs are **generated** where possible (schema → dictionary, CLI `--help` → docs), so they cannot drift.
- [ ] 2.5 Every doc carries a "last reviewed" date or commit, and CI fails or warns on docs older than N days or on broken links.
- [ ] 2.6 Docs state how to cite the project (links to `CITATION.cff`, Dimension 3) [17].
- [ ] 2.7 The OpenSSF Best Practices passing criteria for basic project documentation (what the software does, how to obtain it, provide feedback, and contribute) are met [8].

**Evidence to collect**

```bash
tree -L 2 docs/            # look for tutorials/ how-to/ reference/ explanation/ (or an equivalent mapping)
grep -rIl "Last reviewed\|last_reviewed" docs/ | wc -l
git log -1 --format=%cs -- docs/ ; git log -1 --format=%cs -- src/ pipeline/
# link check (e.g., lychee or markdown-link-check) output from CI
```

**Anchors**

| 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|
| README only | Scattered docs, no structure, visibly stale | Structured docs with some Diátaxis types missing or mixed; methodology partial; some drift from code | All four types present; methodology covers every published metric; link check and doc freshness enforced in CI | Everything in 4, plus generated reference docs, doc-coverage metric tracked, and docs versioned with releases and published (e.g., on the Pages site) |

---

### Dimension 3 — Versioning, release & changelog (Weight 7%)

**Intent:** Every published dataset or dashboard state maps to an immutable, citable release with a human-readable change history.

**Criteria checklist**

- [ ] 3.1 Releases use **SemVer 2.0.0** `MAJOR.MINOR.PATCH` [16]. For a data pipeline, document what counts as a breaking change, e.g., a column rename or removed metric = MAJOR, a new metric or new fiscal year = MINOR, a correction = PATCH. The OpenSSF Best Practices criteria suggest semantic or calendar versioning [8].
- [ ] 3.2 `CHANGELOG.md` follows **Keep a Changelog 1.1.0**: an `Unreleased` section, grouped `Added/Changed/Deprecated/Removed/Fixed/Security`, dated versions, and human-written (not a commit dump) [15].
- [ ] 3.3 **Data corrections** are logged in the changelog with the affected figures, old value → new value, and cause.
- [ ] 3.4 `CITATION.cff` is valid against **CFF schema 1.2.0** (`cff-version: 1.2.0`, valid YAML 1.2) and its version and date match the latest release [17][18].
- [ ] 3.5 Git tags are protected. Releases are created by CI, not by hand, and ideally **signed** (Scorecard `Signed-Releases`) [7].
- [ ] 3.6 Each release archives a snapshot of the outputs (e.g., a release asset or DOI-minting archive) so that figures cited in the past remain retrievable.

**Evidence to collect**

```bash
git tag --sort=-creatordate | head -20
gh release list --limit 20
head -60 CHANGELOG.md
cffconvert --validate -i CITATION.cff   # or: pip install cffconvert
grep -E "^(version|date-released|cff-version):" CITATION.cff
```

**Anchors**

| 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|
| No tags, no changelog | Occasional tags; changelog absent or a commit dump | SemVer tags plus Keep-a-Changelog file, with gaps (missing versions, no data-correction log, CITATION.cff out of date) | Release workflow enforces SemVer, changelog entry, and CFF validation; tags protected | Everything in 4, plus signed releases/attestations, archived DOI per release, and release cadence and correction counts tracked |

---

### Dimension 4 — Source fidelity & data provenance (Weight 14%)

**Intent:** Every number on the dashboard can be traced to an exact upstream public record (URL, retrieval date, checksum, version) through documented, deterministic transformations.

**Criteria checklist**

- [ ] 4.1 A **source registry** (machine-readable, e.g. `sources.yml` or a DCAT-style `data.json`) lists every upstream dataset with title, publisher, landing URL, download URL, license/access level, temporal coverage, and update frequency. Model the fields on **DCAT-US / Project Open Data** (v1.1 is the widely used legacy schema; v3.0 is its successor) [37][38][39].
- [ ] 4.2 Each ingested raw file is recorded with **retrieval timestamp, HTTP source URL, and SHA-256 checksum**. Raw files are immutable, and re-downloads that change the checksum are flagged.
- [ ] 4.3 Lineage covers raw → staged → modeled → published at table and column level (e.g., DuckDB SQL files or dbt-style models with documented upstreams). Provenance, meaning *who built it, by what process, from which inputs*, mirrors the SLSA provenance concept [27].
- [ ] 4.4 Reference CSVs committed to the repo have a header comment or a sidecar `.meta.yml` naming their origin, the edit history, and who verified them.
- [ ] 4.5 **Reconciliation tests** check published totals against official control totals (e.g., the agency's published budget total for FY X) within a documented tolerance.
- [ ] 4.6 The FAIR principles are applied: data and metadata are **Findable** (persistent identifier, rich metadata), **Accessible**, **Interoperable** (open formats, standard vocabularies), and **Reusable** (clear license, provenance) [22].
- [ ] 4.7 Federal Data Strategy principle of accountability: "assign responsibility, audit data practices, document and learn from results" [40].

**Evidence to collect**

```bash
ls data/raw data/reference data/manifests 2>/dev/null; cat <sources registry file>
# Checksums recorded vs. actual:
sha256sum data/raw/* | diff - data/manifests/checksums.sha256
grep -rIn "control_total\|reconcil" tests/ | head
python -c "import json; d=json.load(open('<data.json>')); print(len(d['dataset']))"  # if DCAT-US catalog exists
# Pick 5 published dashboard figures and trace each one in the Accuracy-audit matrix (Section 6)
```

**Anchors**

| 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|
| Sources not listed; numbers cannot be traced | Sources named in README prose only | Registry exists, but checksums/retrieval dates are partial, some reference CSVs are unexplained, and reconciliation covers only some totals | Machine-readable registry for all sources; checksums verified in CI; lineage for every published table; reconciliation tests block release | Everything in 4, plus DCAT-US-compatible catalog published with the dashboard, signed provenance for build outputs, and an independent tracer reproduces a 100% sample in the Accuracy-audit matrix |

---

### Dimension 5 — Data governance & data dictionary (Weight 10%)

**Intent:** Every published field is defined, typed, owned, and validated, and every dataset has a datasheet.

**Criteria checklist**

- [ ] 5.1 A **data dictionary** covers every published table/column with name, type, unit (nominal vs. real dollars, base year), allowed values or range, null semantics, source column, and definition.
- [ ] 5.2 The dictionary is **machine-readable** (YAML/JSON/Frictionless/JSON Schema) and **enforced** by schema tests in CI (types, uniqueness, not-null, referential integrity, accepted ranges).
- [ ] 5.3 Each curated dataset has a **Datasheet for Datasets** covering motivation, composition, collection process, preprocessing/cleaning, uses, distribution, and maintenance [24][25].
- [ ] 5.4 Data ownership/stewardship is assigned per dataset, consistent with Federal Data Strategy governance practices [40][41] and CODEOWNERS for `data/` paths [5].
- [ ] 5.5 Metadata uses or maps to DCAT-US fields (title, description, keyword, modified, publisher, contactPoint, identifier, accessLevel, license) [37][39].
- [ ] 5.6 Disclosure review: no PII; small-cell or suppression rules are documented where needed; the license is compatible with upstream terms.
- [ ] 5.7 Retention and versioning policy for published data (what is kept, for how long, how corrections are issued).

**Evidence to collect**

```bash
ls docs/reference/data_dictionary* schemas/ 2>/dev/null
# Coverage: published columns vs. dictionary entries
duckdb <db> -c "SELECT table_name, column_name FROM information_schema.columns WHERE table_schema='<published>'" > cols.txt
# compare against dictionary keys
ls docs/datasheets/ 2>/dev/null
grep -rIn "schema\|expect_\|not_null\|unique" tests/ | wc -l
```

**Anchors**

| 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|
| No dictionary | Partial prose dictionary | Dictionary covers most columns; units/nulls inconsistent; datasheets missing for some datasets | 100% column coverage, machine-readable, schema tests block merge; datasheet per dataset; stewards named | Everything in 4, plus coverage metric reported in CI, dictionary/datasheets published alongside the dashboard, and metadata exported in DCAT-US form |

---

### Dimension 6 — Statistical/ML validation & model documentation (Weight 12%)

**Intent:** Any model or statistical estimate on the dashboard is validated appropriately, documented, and presented with its uncertainty and limitations.

**Criteria checklist**

- [ ] 6.1 Every model has a **Model Card** with model details, intended use (and out-of-scope uses), factors, metrics, evaluation data, training data, quantitative analyses, ethical considerations, and caveats/recommendations [23].
- [ ] 6.2 Model cards report performance **disaggregated** across relevant subgroups (e.g., agency, program size, fiscal year), not only an aggregate. This is the core proposal of Mitchell et al. [23].
- [ ] 6.3 Training and evaluation data are documented by a datasheet (companion to the model card) [23][24].
- [ ] 6.4 Validation design suits the data: time-aware splits for fiscal time series (no leakage from future years), baseline comparison (naïve or prior-year), and uncertainty intervals on published estimates.
- [ ] 6.5 Fixed random seeds and pinned library versions so metrics in the card are reproducible (links to Dimension 7) [21].
- [ ] 6.6 **Metric regression tests** in CI: retraining that degrades a metric beyond tolerance, or changes a published estimate beyond tolerance, fails the build or requires explicit sign-off.
- [ ] 6.7 The dashboard states each model's limitations in plain language next to model-derived figures.
- [ ] 6.8 Model cards are versioned with the release and record the commit SHA and data snapshot used.

**Evidence to collect**

```bash
ls models/ docs/model_cards/ 2>/dev/null
for f in docs/model_cards/*.md; do echo "== $f"; grep -E "^#+ " "$f"; done   # check section coverage vs. [23]
grep -rIn "random_state\|seed" src/ models/ | head
grep -rIn "TimeSeriesSplit\|train_test_split\|cutoff" src/ | head
ls tests/ | grep -i "model\|metric\|regression"
```

**Anchors**

| 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|
| Models present with no documentation | Notebook commentary only; no held-out validation | Model cards exist but miss sections (e.g., no disaggregated metrics or caveats); validation not time-aware; no uncertainty | Complete model card per model; appropriate validation; seeds pinned; metric regression tests gate merges | Everything in 4, plus metric history tracked across releases, independent reproduction of card metrics, and uncertainty shown on the dashboard |

---

### Dimension 7 — Reproducibility & environment pinning (Weight 10%)

**Intent:** A third party can rebuild every published artifact from a clean checkout and get byte-identical (or tolerance-identical) results.

**Criteria checklist**

- [ ] 7.1 Reproducibility in The Turing Way sense: the data and code are available to fully rerun the analysis [43].
- [ ] 7.2 The runtime environment is **fully pinned**: a lockfile with hashes (`uv.lock` / `poetry.lock` / `requirements.txt` with `--hash`), pinned Python version, pinned DuckDB version. Use a package manager to record exact versions [21]. Scorecard `Pinned-Dependencies` recommends hash pinning plus an update tool [7].
- [ ] 7.3 Optional container or Nix/conda spec with digests (images pinned by `@sha256:`) [7].
- [ ] 7.4 One documented command rebuilds everything (`make all`, `just build`, `python -m pipeline run`) from raw sources or from archived raw snapshots.
- [ ] 7.5 Determinism: fixed seeds, stable sort orders, explicit timezone/locale, no wall-clock-dependent logic without an injected "as-of" date.
- [ ] 7.6 CI performs a **clean-room rebuild** and compares output checksums (or tolerance diffs) with the committed or published artifacts.
- [ ] 7.7 FAIR "Reusable": outputs carry license and provenance metadata [22].

**Evidence to collect**

```bash
ls pyproject.toml uv.lock poetry.lock requirements*.txt environment.yml Dockerfile .python-version 2>/dev/null
grep -c "\-\-hash=" requirements*.txt 2>/dev/null
grep -n "duckdb" pyproject.toml *.lock 2>/dev/null | head
# Clean-room rebuild:
git clone --depth 1 <repo> /tmp/rr && cd /tmp/rr && <documented build command> && sha256sum <outputs> | diff - <published checksums>
```

**Anchors**

| 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|
| Cannot be rebuilt; undocumented steps | Rebuild possible with manual steps; unpinned deps | Lockfile exists, but some steps are manual or non-deterministic, or raw inputs are not archived | One-command build, hash-pinned lockfile, deterministic; CI clean-room rebuild verifies outputs | Everything in 4, plus an independent party has reproduced outputs (documented), archived environment and data snapshots per release, and the reproducibility check is published as a badge or report |

---

### Dimension 8 — CI/CD, testing & quality gates (Weight 12%)

**Intent:** Automated checks catch code, data, and presentation errors before they reach the public dashboard.

**Criteria checklist**

- [ ] 8.1 CI runs on every PR and push to the default branch (Scorecard `CI-Tests`) [7]. Fast automated tests run on every commit, as DORA describes for continuous integration [35].
- [ ] 8.2 The test pyramid covers unit tests (transform functions), **data tests** (schema, ranges, row counts, reconciliation; Dimensions 4–5), model tests (Dimension 6), and dashboard smoke tests (build succeeds, key figures render, links valid).
- [ ] 8.3 Coverage is measured with an enforced threshold. The OpenSSF Best Practices criteria require an automated test suite and policies for adding tests with new functionality [8].
- [ ] 8.4 Static analysis and lint (ruff/mypy/sqlfluff), plus SAST (e.g., CodeQL), corresponding to Scorecard `SAST` [7].
- [ ] 8.5 **Required status checks** gate merges to the protected default branch [31]. Job names are unique across workflows to avoid ambiguous required checks [31].
- [ ] 8.6 Deployment to GitHub Pages happens only from the default branch or tags, after all gates pass, and through an environment with protection rules.
- [ ] 8.7 Scheduled (cron) pipeline runs detect upstream source changes, open an issue or PR, and never auto-publish without the gates.
- [ ] 8.8 Flaky-test and CI duration metrics are tracked.

**Evidence to collect**

```bash
ls .github/workflows/; grep -n "on:" -A6 .github/workflows/*.yml
gh api repos/<owner>/<repo>/branches/<default>/protection --jq '.required_status_checks'
gh api repos/<owner>/<repo>/rulesets
gh run list --limit 50 --json conclusion,name,createdAt,updatedAt
pytest --cov --cov-report=term | tail -5
grep -n "environment:" .github/workflows/*pages*.yml
```

**Anchors**

| 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|
| No CI | CI exists but is advisory, frequently red, or ignored | CI runs unit tests; data/model tests partial; checks not required for merge; deploy not gated | Full test pyramid incl. data tests; required status checks; SAST; gated Pages deploy | Everything in 4, plus coverage/flake/duration trends tracked, mutation or golden-figure tests on published numbers, and a public CI status badge |

---

### Dimension 9 — Supply-chain & security (Weight 10%)

**Intent:** The build and its dependencies resist tampering, and integrity claims can be verified externally.

**Criteria checklist**

- [ ] 9.1 **Third-party actions pinned to full-length commit SHAs.** GitHub says this is "currently the only way to use an action as an immutable release". Verify the SHA belongs to the action's own repository, not a fork [28]. Org/repo policy can enforce SHA pinning [29].
- [ ] 9.2 **Least-privilege `GITHUB_TOKEN`:** top-level `permissions:` set to read-only (e.g., `contents: read`), with write scopes granted per job only where needed [28][42]. Scorecard `Token-Permissions` [7].
- [ ] 9.3 No dangerous workflow patterns (e.g., untrusted `${{ github.event.* }}` interpolated into `run:`, `pull_request_target` with checkout of PR head). Scorecard `Dangerous-Workflow` is rated Critical [7][28].
- [ ] 9.4 **Dependabot** (or equivalent) is configured for `pip`/`uv` and `github-actions` ecosystems so pinned SHAs are updated [30]. Scorecard `Dependency-Update-Tool` [7].
- [ ] 9.5 Known-vulnerability scanning (Dependabot alerts / OSV). Scorecard `Vulnerabilities` [7].
- [ ] 9.6 No checked-in binaries (Scorecard `Binary-Artifacts`). Data files are exempt but must be documented (Dimension 4) [7].
- [ ] 9.7 Secrets handled through GitHub secrets/OIDC, never in code. Secret scanning and push protection enabled.
- [ ] 9.8 **SSDF alignment** (NIST SP 800-218 v1.1): practices mapped across *Prepare the Organization (PO), Protect the Software (PS), Produce Well-Secured Software (PW), Respond to Vulnerabilities (RV)* [26]. NIST frames SSDF as a risk-based basis, not a checklist [26].
- [ ] 9.9 **SLSA Build level** declared and met: L1 provenance exists; L2 signed provenance from a hosted build platform; L3 hardened build platform [27]. GitHub Actions artifact attestations can supply L2-style provenance for dashboard bundles and data releases.
- [ ] 9.10 **OpenSSF Scorecard** runs on a schedule (e.g., `ossf/scorecard-action`) and results are published. Target ≥ 7.0 aggregate [7].
- [ ] 9.11 OpenSSF Best Practices badge: passing level or higher (Scorecard `CII-Best-Practices`) [8][9][7].

**Evidence to collect**

```bash
# Unpinned actions (anything not @<40-hex>):
grep -RhoE "uses:\s*[^ ]+@[^ ]+" .github/workflows | grep -vE "@[0-9a-f]{40}" | sort -u
# Token permissions:
grep -nE "^permissions:|^\s+permissions:" -A4 .github/workflows/*.yml
grep -nE "pull_request_target|\\$\\{\\{\s*github\.event\." .github/workflows/*.yml
cat .github/dependabot.yml
docker run --rm -e GITHUB_AUTH_TOKEN gcr.io/openssf/scorecard:stable --repo=github.com/<owner>/<repo> --format=json > scorecard.json
gh api repos/<owner>/<repo>/attestations/<subject-digest>   # if attestations are used
gh api repos/<owner>/<repo> --jq '.security_and_analysis'
```

**Anchors**

| 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|
| Tag-pinned or `@main` actions, default write token, no dependency updates | Some hardening; no policy | Most actions SHA-pinned; top-level read-only permissions in most workflows; Dependabot for one ecosystem; no Scorecard | All actions SHA-pinned (policy-enforced); least-privilege tokens everywhere; Dependabot for all ecosystems; secret scanning; Scorecard runs in CI | Everything in 4, plus Scorecard ≥ 8 published, Best Practices badge, signed provenance/attestations (SLSA Build L2+), and a written SSDF practice mapping |

---

### Dimension 10 — Change management: PRs, branches, reviews (Weight 7%)

**Intent:** Changes arrive in small, reviewed, traceable increments; branches are short-lived; the default branch is always releasable.

**Criteria checklist**

- [ ] 10.1 **Small, focused changes.** Google's guidance is that small CLs are reviewed faster and more thoroughly, and it's better to err toward too small [33]. PR descriptions explain the what and the why [34].
- [ ] 10.2 **Trunk-based development / small batches:** work is integrated into trunk at least daily in small pieces, with short-lived branches [35][36].
- [ ] 10.3 **Protected default branch:** PR required, ≥ 1 approving review, stale approvals dismissed on new commits, code-owner review for owned paths, rules apply to admins [31][5]. Scorecard `Branch-Protection` and `Code-Review` [7].
- [ ] 10.4 **"Automatically delete head branches"** enabled, so merged branches do not accumulate [32].
- [ ] 10.5 Branch hygiene measured with **CHAOSS Branch Lifecycle** (creation, persistence, deletion of branches) [12].
- [ ] 10.6 Flow metrics tracked: **CHAOSS Change Request Closure Ratio** (closed vs. open PRs in a period) [10], **Time to First Response** [11], **Time to Close** [13], and optionally the **Change Request Acceptance Ratio** [14].
- [ ] 10.7 Methodology-affecting changes (formulas, sources, model changes) require a labeled PR, a changelog entry (Dimension 3), and a governance sign-off (Dimension 1).
- [ ] 10.8 Linear or traceable history: squash or rebase policy is documented, and each commit/PR references an issue.

**Evidence to collect**

```bash
gh api repos/<owner>/<repo> --jq '{delete_branch_on_merge, allow_squash_merge, allow_merge_commit, allow_rebase_merge}'
gh api repos/<owner>/<repo>/branches/<default>/protection
git branch -r --merged origin/<default> | grep -v HEAD | wc -l     # stale merged branches
git for-each-ref --sort=committerdate refs/remotes --format='%(committerdate:short) %(refname:short)' | head
# PR size distribution and timing, last 90 days:
gh pr list --state all --limit 200 --json number,additions,deletions,createdAt,closedAt,mergedAt,reviews
```

**Anchors**

| 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|
| Direct pushes to default branch; no reviews | PRs sometimes used; long-lived branches; huge PRs | PRs standard; protection partial (e.g., admins bypass, no stale-review dismissal); many stale branches | Full branch protection/rulesets; code-owner reviews; auto-delete on; median PR small; branches short-lived | Everything in 4, plus CHAOSS closure ratio, time-to-first-response, time-to-close, and branch-lifecycle metrics published and trended, and Scorecard Branch-Protection/Code-Review at 10 |

---

## 5. Scoring sheet (blank)

**Repository:** `<owner/repo>` · **Commit SHA audited:** `<sha>` · **Audit date:** `<YYYY-MM-DD>` · **Auditor(s):** `<names>` · **Template version:** 1.0

| # | Dimension | Weight | Score (1–5) | Weighted (= W × S / 5) | Evidence (links / file paths) |
|---|---|---|---|---|---|
| 1 | Community health & governance | 8 | | | |
| 2 | Documentation architecture & currency | 10 | | | |
| 3 | Versioning, release & changelog | 7 | | | |
| 4 | Source fidelity & data provenance | 14 | | | |
| 5 | Data governance & data dictionary | 10 | | | |
| 6 | Statistical/ML validation & model documentation | 12 | | | |
| 7 | Reproducibility & environment pinning | 10 | | | |
| 8 | CI/CD, testing & quality gates | 12 | | | |
| 9 | Supply-chain & security | 10 | | | |
| 10 | Change management (PRs, branches, reviews) | 7 | | | |
| | **Total** | **100** | — | **/100** | |

**Gate check** (Dimensions 4, 7, 9 each ≥ 3): ☐ Pass ☐ Fail  
**Interpretation band:** ☐ Audit-grade ☐ Production-grade ☐ Developing ☐ Prototype  
**External reference scores:** OpenSSF Scorecard aggregate: `__/10` · Best Practices badge level: `____` · GitHub community health %: `___`

---

## 6. Accuracy-audit matrix (blank)

Use this to trace a sample of **published figures** (dashboard numbers, README claims, model-card metrics, reference-CSV values) back to the primary source. Recommended sample: every headline KPI plus ≥ 10 random figures per release.

| Area | Standard (cited) | Current state | Gap | Severity | Fix | Effort |
|---|---|---|---|---|---|---|
| *e.g., Dashboard KPI "<name>" = <value>* | *Traceable to source + reconciles to control total (Dim. 4; FAIR R1.2 provenance [22])* | *Value shown; source file + query identified; recomputed = <value>* | *e.g., differs by <x> due to <reason>* | *Critical / High / Medium / Low* | *e.g., correct join; add reconciliation test* | *S / M / L* |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |

*Optional extra columns for detailed tracing:* Published location (URL/file:line) · Claimed value · Upstream source (registry ID, URL, retrieval date, SHA-256) · Recomputed value · Tolerance · Match (Y/N).

---

## 7. Gap-analysis matrix (blank)

One row per unmet or partly met criterion from Section 4. Reference the criterion ID (e.g., `9.1`).

| Area | Standard (cited) | Current state | Gap | Severity | Fix | Effort |
|---|---|---|---|---|---|---|
| *e.g., 9.1 Action pinning* | *GitHub Actions secure use: pin to full-length SHA [28]; Scorecard Pinned-Dependencies [7]* | *<n> of <m> `uses:` refs are tag-pinned* | *Mutable tags allow upstream code substitution* | *High* | *Pin to SHAs; enable SHA-pinning policy [29]; Dependabot github-actions [30]* | *S* |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |

**Severity scale:**  
- **Critical:** a published figure is wrong or untraceable, or the build is exploitable.  
- **High:** a gate is missing, so an error *could* be published undetected.  
- **Medium:** the practice is present but unenforced or unmeasured.  
- **Low:** hygiene or documentation polish.

**Effort scale:** **S** ≤ 1 day · **M** ≤ 1 week · **L** > 1 week.

---

## 8. References

All URLs below were returned by live web searches run on 2026-12-09 (page [7] was also fetched directly). Each was accessed 2026-12-09.

1. *Creating a default community health file*. GitHub Docs (GitHub, Inc.). https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file — accessed 2026-12-09.
2. *About community profiles for public repositories*. GitHub Docs (GitHub, Inc.). https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/about-community-profiles-for-public-repositories — accessed 2026-12-09.
3. *REST API endpoints for community metrics (Get community profile metrics)*. GitHub Docs (GitHub, Inc.). https://docs.github.com/en/rest/metrics/community — accessed 2026-12-09.
4. *About issue and pull request templates*. GitHub Docs (GitHub, Inc.). https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/about-issue-and-pull-request-templates — accessed 2026-12-09.
5. *About code owners*. GitHub Docs (GitHub, Inc.). https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners — accessed 2026-12-09.
6. *Adding a security policy to your repository*. GitHub Docs (GitHub, Inc.). https://docs.github.com/en/code-security/getting-started/adding-a-security-policy-to-your-repository — accessed 2026-12-09.
7. *OpenSSF Scorecard* (README: default checks, risk levels, descriptions). Open Source Security Foundation. https://github.com/ossf/scorecard — accessed 2026-12-09.
8. *FLOSS Best Practices Criteria (Passing Badge)*. OpenSSF Best Practices Badge Program. https://bestpractices.dev/criteria/0 — accessed 2026-12-09. (All levels: https://www.bestpractices.dev/criteria)
9. *Best Practices Badge Program*. Open Source Security Foundation. https://openssf.org/best-practices-badge/ — accessed 2026-12-09.
10. *Change Request Closure Ratio* (metric). CHAOSS Project, Linux Foundation. https://chaoss.community/kb/metric-change-request-closure-ratio/ — accessed 2026-12-09.
11. *Time to First Response* (metric). CHAOSS Project, Linux Foundation. https://chaoss.community/kb/metric-time-to-first-response/ — accessed 2026-12-09.
12. *Branch Lifecycle* (metric). CHAOSS Project, Linux Foundation. https://www.chaoss.community/?p=3590 — accessed 2026-12-09.
13. *Time to Close* (metric). CHAOSS Project, Linux Foundation. https://chaoss.community/metric-time-to-close/ — accessed 2026-12-09.
14. *Change Request Acceptance Ratio* (metric). CHAOSS Project, Linux Foundation. https://chaoss.community/metric-change-request-acceptance-ratio/ — accessed 2026-12-09.
15. *Keep a Changelog 1.1.0*. O. Lacan et al., keepachangelog.com. https://keepachangelog.com/en/1.1.0/ — accessed 2026-12-09.
16. *Semantic Versioning 2.0.0*. T. Preston-Werner, semver.org. https://semver.org/ — accessed 2026-12-09.
17. *Guide to Citation File Format schema version 1.2.0* (schema-guide.md). Citation File Format project (GitHub). https://github.com/citation-file-format/citation-file-format/blob/1.2.0/schema-guide.md — accessed 2026-12-09.
18. Druskat, S. et al. *Citation File Format* (v1.2.0 release, 2021). Zenodo. https://zenodo.org/records/5171937 — accessed 2026-12-09.
19. *Diátaxis: A systematic approach to technical documentation authoring*. D. Procida, diataxis.fr. https://diataxis.fr/ — accessed 2026-12-09.
20. *Start here: Diátaxis in five minutes*. D. Procida, diataxis.fr. https://www.diataxis.fr/start-here/ — accessed 2026-12-09.
21. *Package Management Systems*. The Turing Way Community, The Alan Turing Institute. https://book.the-turing-way.org/reproducible-research/renv/renv-package — accessed 2026-12-09.
22. Wilkinson, M. D. et al. (2016). *The FAIR Guiding Principles for scientific data management and stewardship*. Scientific Data 3, 160018 (Nature Portfolio). https://www.nature.com/articles/sdata201618 — accessed 2026-12-09. (PMC: https://pmc.ncbi.nlm.nih.gov/articles/PMC4792175/)
23. Mitchell, M. et al. (2019). *Model Cards for Model Reporting*. FAT* 2019; arXiv:1810.03993. https://arxiv.org/abs/1810.03993v2 — accessed 2026-12-09.
24. Gebru, T. et al. (2021). *Datasheets for Datasets*. Communications of the ACM 64(12):86–92; arXiv:1803.09010. https://arxiv.org/pdf/1803.09010 — accessed 2026-12-09.
25. *Datasheets for Datasets* (publication page). Microsoft Research. https://www.microsoft.com/en-us/research/publication/datasheets-for-datasets/ — accessed 2026-12-09.
26. Souppaya, M., Scarfone, K., Dodson, D. (2022). *SP 800-218, Secure Software Development Framework (SSDF) Version 1.1*. NIST CSRC. https://csrc.nist.gov/pubs/sp/800/218/final — accessed 2026-12-09. (PDF: https://nvlpubs.nist.gov/nistpubs/specialpublications/nist.sp.800-218.pdf)
27. *SLSA specification: Security levels* (v1.1). OpenSSF SLSA project. https://slsa.dev/spec/v1.1/levels — accessed 2026-12-09. (v1.0 levels: https://slsa.dev/spec/v1.0/levels; v1.2: https://slsa.dev/spec/v1.2/onepage)
28. *Secure use reference* (GitHub Actions security hardening). GitHub Docs (GitHub, Inc.). https://docs.github.com/en/actions/reference/security/secure-use — accessed 2026-12-09.
29. *GitHub Actions policy now supports blocking and SHA pinning actions* (2025-08-15). GitHub Changelog. https://github.blog/changelog/2025-08-15-github-actions-policy-now-supports-blocking-and-sha-pinning-actions/ — accessed 2026-12-09.
30. *Keeping your actions up to date with Dependabot*. GitHub Docs (GitHub, Inc.). https://docs.github.com/en/code-security/dependabot/working-with-dependabot/keeping-your-actions-up-to-date-with-dependabot — accessed 2026-12-09.
31. *About protected branches*. GitHub Docs (GitHub, Inc.). https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches — accessed 2026-12-09.
32. *Managing the automatic deletion of branches*. GitHub Docs (GitHub, Inc.). https://docs.github.com/en/enterprise-cloud@latest/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-the-automatic-deletion-of-branches — accessed 2026-12-09.
33. *Small CLs*. Google Engineering Practices Documentation (Google). https://google.github.io/eng-practices/review/developer/small-cls.html — accessed 2026-12-09.
34. *Writing good CL descriptions*. Google Engineering Practices Documentation (Google). https://google.github.io/eng-practices/review/developer/cl-descriptions.html — accessed 2026-12-09.
35. *Capabilities: Trunk-based development*. DORA (Google Cloud). https://dora.dev/capabilities/trunk-based-development/ — accessed 2026-12-09.
36. *Capabilities: Working in small batches*. DORA (Google Cloud). https://dora.dev/capabilities/working-in-small-batches/ — accessed 2026-12-09.
37. *DCAT-US Schema v1.1 (Project Open Data Metadata Schema)*. resources.data.gov (GSA / Federal CDO Council). https://resources.data.gov/resources/dcat-us/ — accessed 2026-12-09.
38. *DCAT-US Schema v3.0*. resources.data.gov (GSA / Federal CDO Council / FCSM). https://resources.data.gov/resources/dcat-us3/ — accessed 2026-12-09.
39. *Project Open Data Metadata Schema v1.1*. Project Open Data (U.S. CIO Council). https://project-open-data.cio.gov/v1.1/schema — accessed 2026-12-09.
40. *Federal Data Strategy: Principles*. strategy.data.gov (U.S. Office of Management and Budget). https://strategy.data.gov/principles — accessed 2026-12-09. (Practices: https://strategy.data.gov/practices/)
41. *Data Governance Playbook* (in support of the Federal Data Strategy). resources.data.gov. https://resources.data.gov/assets/documents/fds-data-governance-playbook.pdf — accessed 2026-12-09.
42. *Securing GitHub Actions Workflows*. GitHub Well-Architected Framework (GitHub, Inc.). https://wellarchitected.github.com/library/application-security/recommendations/actions-security/ — accessed 2026-12-09.
43. *Guide for Reproducible Research*. The Turing Way Community, The Alan Turing Institute. https://book.the-turing-way.org/reproducible-research — accessed 2026-12-09.

### Source-confirmation notes

- **docs.github.com could not be fetched directly** from this session (host not on the network allow-list). Claims attributed to [1]–[6], [28], [30]–[32] rely on search-result snippets of those pages, not full-page reads. Re-verify the exact wording before quoting in a formal audit.
- **OpenSSF Scorecard check list [7]** was confirmed by fetching the repository README (18 default checks plus their risk levels). The detailed `docs/checks.md` appeared only as a redirect URL in search results and was not cited.
- **SLSA version:** search results conflict on whether v1.1 or v1.2 is current. Citation [27] uses v1.1 levels. Confirm the current version on slsa.dev before stating a level.
- **NIST SSDF:** v1.1 (SP 800-218, Feb 2022) is the final version cited. Search results also mentioned an initial public draft SP 800-218r1 (SSDF v1.2, dated 2025-12-17), but no primary URL for that draft was confirmed, so it is not cited.
- **Federal Data Strategy [40]:** strategy.data.gov reports that its content is moving to resources.data.gov. The URL was valid in search results, but it may redirect.
- **FAIR sub-principle IDs** (e.g., R1.2), the **Model Card section list**, and the **SSDF practice groups (PO/PS/PW/RV)** come from the cited primary documents as commonly known. The search snippets confirmed each paper's core proposal but did not reproduce every section heading.
- **Google small-CL line counts:** third-party sites quote specific line thresholds (about 100 or 200 lines). The official page [33] does not frame size as a line count, so this template sets no numeric threshold. Choose one locally and record it in CONTRIBUTING.
