# B. Document map: GMI Savings Tracker v3

Repository `/home/user/gmi-savings-tracker-v3`. Baseline is `4ab636b` (Release 4.0.0, 2026-11-20). While this audit ran, the checked-out branch `claude/ecstatic-hopper-okl6j8` gained commit `a97e628` (2026-12-09), which adds `docs/repo-health/pull-requests.md`. That file is included and flagged. Audit date 2026-12-09. Read-only audit; nothing in the repository was changed.
Machine-readable version: `document-map.csv` (same folder, 123 rows, 11 columns).

## 1. Summary

- **Files mapped:** 123 documentation-type files. Of these, **47 are Markdown**. The earlier pass counted 38. 46 are tracked at 4ab636b, plus 1 added in a97e628: 8 root/.github files and 39 under docs/, legacy/, mcp_server/ and tests/. Also mapped: CITATION.cff, LICENSE, 13 non-Markdown .github files, 25 non-Markdown docs files (CSV, JSON, .mmd), 31 reference CSVs, 2 notebook files, legacy/MANIFEST.csv, and two site_data manifest files (manifest.csv, snapshot.json).
- 35 PNG figures under docs/figures/ are left out of the table. All 23 image links resolve. 9 PNGs are not embedded in any Markdown file: budget_by_stage, check_history, dashboard_overview, data_hierarchy, pipeline.png, readme/catalog, vendor_concentration, overview/childcare_program and overview/program_screen. They are only named in text.
- **Markdown orphans (no inbound relative link from any .md; README is the root):** **26 of 46** non-root Markdown docs. 9 model cards are reachable only through README's directory link `docs/models` (README:74, :263). Only `challenger.md`, `forecast.md` and `grant_groups.md` receive a file link, and those links come from other model cards.
- **Links:** 65 relative links (23 image), 155 external, 3 in-page anchors (all resolve). **7 broken relative links**, 6 are GitHub-UI-relative paths that only work when the file is viewed on github.com: SUPPORT.md:10, :11, :12, :13 (x2) and CODE_OF_CONDUCT.md:63. 1 is a missing target: docs/repo-health/pull-requests.md:3 links `AUDIT-2026-12-09.md`, which does not exist. There is also 1 broken internal cross-reference in text: data-governance.md:61 points to "section 13", which does not exist. External links were not fetched.
- **No docs index:** there is no docs/README.md or other index. README links 7 of the 46 other Markdown docs (roadmap, data-governance, checks, repo-inventory, refresh-plan, gap-fixes, executive-overview) plus SECURITY.md.
- **Stale or inconsistent:** 52 files carry at least one stale or consistency flag (42 of them Markdown). Rules applied: a version older than 4.0.0 cited as current; an upcoming date that is now past (2026-12-03 scheduled run); counts that disagree with README (145 checks, 63 marts, 31 reference files, 84 published files, 12 model cards, column counts).

| Type | Count | | Diátaxis (all files) | Count | | Diátaxis (Markdown only) | Count |
|---|---|---|---|---|---|---|---|
| reference-data | 31 | | reference | 59 | | reference | 20 |
| doc | 20 | | evidence | 24 | | governance | 8 |
| evidence-table | 12 | | governance | 18 | | evidence | 7 |
| model-card | 11 | | explanation | 9 | | explanation | 6 |
| schema | 7 | | how-to | 6 | | how-to | 6 |
| issue-template | 5 | | n/a | 5 | |  |  |
| workflow | 5 | | tutorial | 2 | |  |  |
| policy | 5 | |  |  | |  |  |
| diagram-source | 3 | |  |  | |  |  |
| research-note | 3 | |  |  | |  |  |
| manifest | 3 | |  |  | |  |  |
| data-table | 2 | |  |  | |  |  |
| codeowners | 1 | |  |  | |  |  |
| config | 1 | |  |  | |  |  |
| template | 1 | |  |  | |  |  |
| ruleset | 1 | |  |  | |  |  |
| changelog | 1 | |  |  | |  |  |
| citation | 1 | |  |  | |  |  |
| licence | 1 | |  |  | |  |  |
| readme | 1 | |  |  | |  |  |
| checklist | 1 | |  |  | |  |  |
| doc (part generated) | 1 | |  |  | |  |  |
| model-card (retired) | 1 | |  |  | |  |  |
| generated report | 1 | |  |  | |  |  |
| runbook | 1 | |  |  | |  |  |
| review-sheet | 1 | |  |  | |  |  |
| notebook-render | 1 | |  |  | |  |  |
| notebook | 1 | |  |  | |  |  |

**Diátaxis gaps:** 1 tutorial (the walkthrough notebook, frozen at the Nov 13 run) and 5 how-to guides. "How to run the pipeline locally", "how to add a reference rule", "how to do a monthly refresh" and "how to review payment leads" are spread across README, refresh-plan.md and LAUNCH_CHECKLIST.md. Reference material dominates.

## 2. Top issues (path:line)

1. `docs/repo-inventory.md:3, :33, :83, :220, :259, :262, :278, :295`: Stale inventory. As of `main@c0f7484` with "620 files in 46 directories" (HEAD has 651 tracked files). CITATION "version 3.2.0" (4.0.0). docs "16 files" (20), leaving out LAUNCH_CHECKLIST, gap-fixes, refresh-plan and itself. reference "30" (31; year_coverage.csv missing). 62 marts (63), site_data 78 (84), "143 checks" (145). The site_data entry is described as "Server entry point (wraps src/mcp/)", a copy-paste error.
2. `README.md:12 / README.md:181 / docs/data-governance.md:4011`: Three different column-documentation counts: badge "2,340 of 2,394", prose "2,441 catalogued and 2,340 documented", generated "2,371 of 2,441".
3. `README.md:200 vs docs/models/payment_screen.md:85 vs docs/data-governance.md:149`: Payment-screen confirmation rate: README and governance say "not measurable" (lever 0). The generated fact block in the model card says "Measured confirmation rate: 8.0% (2 of 25 confirmed)", with lever rates of 2.2/8.0/25.0%.
4. `README.md:64 vs docs/models/forecast.md:56`: README says calibration uses "per-horizon factors". The model card says one pooled factor of 1.63, because the backtest has 28/21/14 scores, below the 20-per-horizon minimum (config/assumptions.yaml `min_scores_per_horizon: 20`).
5. `README.md:277, :292; docs/roadmap.md:13, :225, :235; docs/gap-fixes.md:24`: These docs still describe the first scheduled Extract-and-build run (Dec 3, 2026) as upcoming. That date has passed, and no doc records the outcome. The Phase 6 gate status is unknown.
6. `GOVERNANCE.md:3`: Calls the project "GMI Savings Tracker v2". Also, GOVERNANCE:31 says CODEOWNERS routes review to the maintainer, but CODEOWNERS names `@EVO3-Ecosystem` and .github/rulesets/main.json requires 0 approvals and no code-owner review. LAUNCH_CHECKLIST.md:43 says "one review".
7. `SECURITY.md:1-3`: A 3-line stub with no reporting channel, supported versions or response expectations. .github/ISSUE_TEMPLATE/config.yml:10 ("Follow the steps in SECURITY.md"), SUPPORT.md:14 and CODE_OF_CONDUCT.md:63 all send reporters there.
8. `SUPPORT.md:10-13, CODE_OF_CONDUCT.md:63`: Six GitHub-UI-relative links (`../../issues/new?...`, `../../discussions/new?...`, `../../security`). They break in clones, on Pages, on Hugging Face and in any docs build. Use absolute github.com URLs, as config.yml already does.
9. `docs/models/challenger.md:30, :41; revenue.md:39; opportunities.md:121; recommendations.md:10, :26`: Model cards still say "pending the next pipeline run" or quote superseded numbers ("28 steps to $50.2M", "about 10% has payment evidence"). README:35, :65 and :69 already report the results ($52.6M, 14%, 73% vs 43% coverage, 76% vs 5%).
10. `docs/checks.md:5-48`: The catalog lists 42 checks, while the build runs 145 (README:172, site_data/pipeline_runs.csv, docs/schemas/check_coverage.csv). It has none of the v3.1/v3.2/v4.0 checks (book reconciliation, audit depth, year coverage). CONTRIBUTING.md:7 requires it to stay in step.
11. `docs/executive-overview.md:3, :9, :30, :40; notebooks/walkthrough.ipynb`: Frozen at run 20261113T180346Z: "132 data checks, 131 passed", "$109M to $331M", "30-step path reaches $53M", next step "Run the pipeline in GitHub Actions" (already done). site_data is run 20261119T123559Z. Both predate the 4.0.0 FYTD work.
12. `docs/LAUNCH_CHECKLIST.md:61, :68, :84; docs/refresh-plan.md:24, :65, :68, :81, :93`: The release gate and refresh plan quote 143 checks, 62 marts and 78 site_data CSVs. refresh-plan marks the "62 marts" portfolio figure (D5) as "current".
13. `docs/roadmap.md:208, :212; README.md:299`: Roadmap has no v4.0 entry. D5 ("extracts stop without [token]") was superseded on Nov 17 (repo-settings.md:11). D9 ("Open: approves testing on v2") is moot. README points readers to "decisions D1–D9", but D10–D15 exist.
14. `README.md:263, CHANGELOG.md:99 / docs/models/grant_clusters.md:1`: "12 model cards" includes the RETIRED grant_clusters card. There are 11 live cards, and 9 of them have no file-level link.
15. `docs/data-governance.md:57, :73, :166, :147, §6 (:100-124)`: "All five" portal datasets (six). The small-procurement assumption leaves out the $25,000 pre-Oct-2017 tier added in 4.0.0. §6 change control covers only 14 of 31 reference CSVs.
16. `CHANGELOG.md:28 vs :34`: The same 4.0.0 entry says the payment screen "stays FY2022–FY2026" and "covers FY2010–FY2026". Pre-4.0.0 dated sections are nested under the [4.0.0] heading.

## 3. Full document map (grouped by folder)

Columns are as in `document-map.csv`. In `inbound_links`, "-" means no relative Markdown link, and "mentioned (code span)" lists docs that name the file without linking it.

### (root) (9)

| path | type | diátaxis | purpose | lines | last commit | versions / dates cited | inbound | outbound | orphan | stale flags |
|---|---|---|---|---|---|---|---|---|---|---|
| CHANGELOG.md | changelog | reference | Keep-a-Changelog release history 2.0.0-4.0.0 | 193 | 2026-11-20 | versions: 1.1.0 2.0.0 3.1.0 3.2.0 4.0.0 v1 v2 v2.0.0 v3 v3.1.0 v3.2.0 v4 v4.0.0; dates: 2026-11-10..2026-11-20 (5) | GOVERNANCE.md docs/best-practices.md \| mentioned (code span) in 3: docs/LAUNCH_CHECKLIST.md docs/portfolio-recommendations.md docs/repo-inventory.md | rel 0, img 0, ext 7 | no | CHANGELOG:28 'payment screen stays FY2022-FY2026' contradicts CHANGELOG:34 'covers FY2010-FY2026' (same 4.0.0 entry); pre-4.0.0 dated sections (### 2026-11-19, ### Since 3.2.0) nested under ## [4.0.0] heading; no [3.0.0]; 'Earlier' section lists 'Not done yet' items now done |
| CITATION.cff | citation | governance | CFF citation metadata (version 4.0.0, 2026-11-20) | 35 | 2026-11-19 | versions: 1.2.0 4.0.0 v3; dates: 2026-11-20..2026-11-20 (1) | docs/best-practices.md \| mentioned (code span) in 5: CHANGELOG.md docs/LAUNCH_CHECKLIST.md docs/portfolio-recommendations.md docs/repo-health/pull-requests.md ... | 0 | no | current (4.0.0) |
| CODE_OF_CONDUCT.md | policy | governance | Contributor Covenant 2.1 | 134 | 2026-11-13 | versions: v2 v2.1 | docs/best-practices.md \| mentioned (code span) in 2: docs/LAUNCH_CHECKLIST.md docs/repo-inventory.md | rel 1, img 0, ext 6, BROKEN 1 | no | CODE_OF_CONDUCT:63 GitHub-UI-relative link ../../security (resolves outside repo; works only on github.com blob view) |
| CONTRIBUTING.md | policy | governance | Branch/PR rules, raw-data and reference-CSV rules, contribution licence | 12 | 2026-11-17 | versions: v3 | SUPPORT.md \| mentioned (code span) in 3: CHANGELOG.md docs/LAUNCH_CHECKLIST.md docs/repo-inventory.md | rel 1, img 0, ext 1 | no | 12 lines; no dev setup/test commands; mentions docs/checks.md without linking; LICENSE unlinked |
| GOVERNANCE.md | policy | governance | Roles, decision rules, change control, SemVer, naming | 43 | 2026-11-13 | versions: v2 | docs/best-practices.md \| mentioned (code span) in 2: docs/LAUNCH_CHECKLIST.md docs/repo-inventory.md | rel 1, img 0, ext 2 | no | GOVERNANCE:3 calls project 'GMI Savings Tracker v2' (live is v3, 4.0.0); GOVERNANCE:31 'CODEOWNERS routes review to the maintainer' but CODEOWNERS is @EVO3-Ecosystem and ruleset requires 0 approvals/no code-owner review; GOVERNANCE:33 'parity reports must be regenerated' vs refresh-plan.md:51 'on demand' |
| LICENSE | licence | governance | Proprietary all-rights-reserved licence | 29 | 2026-11-16 |  | README.md \| mentioned (code span) in 4: CONTRIBUTING.md docs/LAUNCH_CHECKLIST.md docs/portfolio-recommendations.md docs/repo-inventory.md | 0 | no | current |
| README.md | readme | explanation | Front door/hub: findings, methods table, data, pipeline, run commands, status, next steps | 305 | 2026-11-20 | versions: 3.2.0 4.0.0 v1 v2 v3 v3.1 v3.1.0 v3.2 v3.2.0 v4 v4.0; dates: 2026-01-26..2026-12-03 (9) | - \| mentioned (code span) in 3: docs/LAUNCH_CHECKLIST.md docs/mcp.md docs/repo-inventory.md | rel 13, img 17, ext 25 | no (root) | README:12 badge '2,340 of 2,394' vs README:181 '2,441 catalogued, 2,340 documented' vs data-governance.md:4011 '2,371 of 2,441'; README:64 'per-horizon factors' but docs/models/forecast.md:56 says one pooled factor (backtest 28/21/14 < 20-min rule); README:277+292 'monthly run has not completed yet / first scheduled run Dec 3, 2026' - date passed (today 2026-12-09), outcome unrecorded; README:200 'confirmation rate is not measurable' vs docs/models/payment_screen.md:85 'Measured confirmation rate 8.0%'; README:299 'decisions D1-D9' but roadmap has D10-D15; README:263 '12 cards' counts retired grant_clusters.md; README:231 make-target list omits fy-audit, notebook, notebook-check, lock, docker-test, forecast-check, overview-figures, gate3; links only 7 of 45 other md docs; no docs index |
| SECURITY.md | policy | governance | Token-handling note | 3 | 2026-11-06 |  | README.md SUPPORT.md \| mentioned (code span) in 2: docs/LAUNCH_CHECKLIST.md docs/repo-inventory.md | 0 | no | 3-line stub: no reporting channel, no supported versions, no response SLA; yet .github/ISSUE_TEMPLATE/config.yml:10 says 'Follow the steps in SECURITY.md' and SUPPORT.md:14 routes security here |
| SUPPORT.md | policy | governance | Where to ask what; self-serve pointers | 30 | 2026-11-17 |  | CONTRIBUTING.md \| mentioned (code span) in 3: CHANGELOG.md docs/LAUNCH_CHECKLIST.md docs/repo-inventory.md | rel 8, img 0, ext 0, BROKEN 5 | no | SUPPORT:10-13 five GitHub-UI-relative links ../../issues/new, ../../discussions/new (broken outside github.com); self-serve paths (SUPPORT:26-30) are code spans, not links |

### .github/ (3)

| path | type | diátaxis | purpose | lines | last commit | versions / dates cited | inbound | outbound | orphan | stale flags |
|---|---|---|---|---|---|---|---|---|---|---|
| .github/CODEOWNERS | codeowners | governance | Routes all paths to @EVO3-Ecosystem | 1 | 2026-11-06 |  | - | 0 | yes | owner is org handle, GOVERNANCE.md:9 names @snapaiarchitect as maintainer |
| .github/dependabot.yml | config | governance | Dependabot for Actions and pip | 14 | 2026-11-13 |  | - \| mentioned (code span) in 2: docs/best-practices.md docs/roadmap.md | 0 | yes |  |
| .github/pull_request_template.md | template | governance | PR checklist | 10 | 2026-11-06 |  | - | 0 | yes | PR template:4 lists phases 1-6 only (roadmap has 7 BI and 8 AI apps); no link to docs/LAUNCH_CHECKLIST.md although LAUNCH_CHECKLIST.md:41 (1.2) requires it; refs data/runs.csv |

### .github/ISSUE_TEMPLATE/ (5)

| path | type | diátaxis | purpose | lines | last commit | versions / dates cited | inbound | outbound | orphan | stale flags |
|---|---|---|---|---|---|---|---|---|---|---|
| .github/ISSUE_TEMPLATE/bug_report.yml | issue-template | governance | Bug report form | 23 | 2026-11-13 |  | - | 0 | yes |  |
| .github/ISSUE_TEMPLATE/config.yml | issue-template | governance | Issue chooser: Discussions Q&A/Ideas, security link | 11 | 2026-11-17 | versions: v3 | - \| mentioned (code span) in 1: docs/repo-settings.md | 0 | yes | config.yml:10 points to SECURITY.md steps that do not exist |
| .github/ISSUE_TEMPLATE/data_issue.yml | issue-template | governance | Data issue form | 14 | 2026-11-06 |  | - | 0 | yes |  |
| .github/ISSUE_TEMPLATE/feature_request.yml | issue-template | governance | Feature request form | 21 | 2026-11-13 |  | - | 0 | yes |  |
| .github/ISSUE_TEMPLATE/phase.yml | issue-template | governance | Roadmap phase tracking form | 15 | 2026-11-06 |  | - | 0 | yes |  |

### .github/rulesets/ (1)

| path | type | diátaxis | purpose | lines | last commit | versions / dates cited | inbound | outbound | orphan | stale flags |
|---|---|---|---|---|---|---|---|---|---|---|
| .github/rulesets/main.json | ruleset | governance | Importable branch ruleset for main | 15 | 2026-11-13 |  | - \| mentioned (code span) in 4: README.md docs/repo-health/pull-requests.md docs/repo-settings.md docs/roadmap.md | 0 | yes | required_approving_review_count 0 and require_code_owner_review false, but docs/LAUNCH_CHECKLIST.md:43 (1.4) says main requires 'CI and one review' |

### .github/workflows/ (5)

| path | type | diátaxis | purpose | lines | last commit | versions / dates cited | inbound | outbound | orphan | stale flags |
|---|---|---|---|---|---|---|---|---|---|---|
| .github/workflows/ci.yml | workflow | n/a | CI: lint, compile, tests, forecast/notebook checks, container | 32 | 2026-11-15 |  | - \| mentioned (code span) in 1: docs/best-practices.md | 0 | yes |  |
| .github/workflows/extract-smoke.yml | workflow | n/a | Monthly (3rd) + manual extract-build-check | 93 | 2026-11-18 |  | - | 0 | yes | first scheduled run (2026-12-03) outcome not recorded in any doc |
| .github/workflows/freshness.yml | workflow | n/a | Weekly portal freshness alert | 106 | 2026-11-17 |  | - \| mentioned (code span) in 1: docs/best-practices.md | 0 | yes |  |
| .github/workflows/pages.yml | workflow | n/a | Pages deploy from site_data/ | 39 | 2026-11-19 |  | - \| mentioned (code span) in 1: docs/repo-settings.md | 0 | yes |  |
| .github/workflows/publish_data.yml | workflow | n/a | Publish site_data to Hugging Face + GitHub release | 60 | 2026-11-10 |  | - \| mentioned (code span) in 1: docs/mcp.md | 0 | yes |  |

### docs/ (20)

| path | type | diátaxis | purpose | lines | last commit | versions / dates cited | inbound | outbound | orphan | stale flags |
|---|---|---|---|---|---|---|---|---|---|---|
| docs/LAUNCH_CHECKLIST.md | checklist | how-to | Green launch checklist numbered by folder (release gate) | 145 | 2026-11-19 | versions: 1.1.1 1.1.2 1.1.3 1.1.4 1.1.5 1.1.6 2.1.1 2.1.2 2.1.3 2.1.4 3.1.1 3.1.2 3.1.3 3.1.4 3.1.5 v1 v2 v3 | - \| mentioned (code span) in 1: CHANGELOG.md | 0 | yes | LAUNCH_CHECKLIST:61 '143 of 143' (now 145); :68 'all 62 mart definitions' (63); :84 '78 CSVs' (84 files in site_data/snapshot.json); :43 'one review' vs ruleset 0; not linked from README or PR template |
| docs/asset-map.csv | data-table | reference | Spend Lens roadmap rows -> v3 status/tab/tables/code (test-enforced) | 26 | 2026-11-18 |  | - \| mentioned (code span) in 3: CHANGELOG.md docs/asset-map.md docs/refresh-plan.md | 0 | yes |  |
| docs/asset-map.md | doc | reference | Column guide for docs/asset-map.csv | 20 | 2026-11-18 | versions: v3 | - \| mentioned (code span) in 1: CHANGELOG.md | 0 | yes | orphan |
| docs/best-practices.md | doc | explanation | Standards map (community, open-data, pipeline, modeling, a11y) with citations | 86 | 2026-11-13 | versions: 1.1.0 v2; dates: 2025-01-10..2026-11-10 (2) | - | rel 7, img 0, ext 41 | yes | best-practices:5 'Last reviewed: November 10, 2026' (pre-v3.1); :66 lists 5 portal datasets (omits 4mca-332u higher-ed); :14-16 still points to MIT-era community set |
| docs/briefs.md | doc | reference | Agency briefs generator + numeric guardrail design | 71 | 2026-11-10 |  | - | 0 | yes | orphan; :71 'not wired into the build or export yet' vs README:204 presenting briefs as part of AI layer |
| docs/briefs_sample.csv | data-table | evidence | Template briefs output (75 agencies) | 76 | 2026-11-19 |  | - \| mentioned (code span) in 1: docs/briefs.md | 0 | yes |  |
| docs/checks.md | doc | reference | Checks catalog (layer, severity, phase) | 50 | 2026-11-20 |  | README.md \| mentioned (code span) in 5: CHANGELOG.md CONTRIBUTING.md SUPPORT.md docs/LAUNCH_CHECKLIST.md ... | 0 | no | lists 42 checks vs 145 in README:172/site_data/run_checks (docs/schemas/check_coverage.csv has 145); no v3.1/v3.2/v4.0 checks (books, audit depth, year coverage); CONTRIBUTING:7 requires it be kept in step |
| docs/data-governance.md | doc (part generated) | governance | Governance: source registry, known issues, lineage, QC, ref-data change control, assumptions, data requests, schemas | 4095 | 2026-11-20 | versions: v2 v3 v3.1; dates: 2024-06-30..2026-11-20 (12) | README.md docs/best-practices.md docs/data-sources.md docs/mcp.md \| mentioned (code span) in 8: GOVERNANCE.md SUPPORT.md docs/models/opportunities.md docs/models/payment_screen.md ... | rel 0, img 0, ext 7 | no | §3 data-governance:57,73,166 'All five' datasets (six, incl. 4mca-332u); :61 refers to 'section 13' (no §13 exists); :147 small-procurement assumption omits the $25,000 pre-Oct-2017 tier added in 4.0.0; §6 covers 14 of 31 reference CSVs; :4011 column count differs from README |
| docs/data-sources.md | doc | reference | Six source datasets: IDs, years, quirks | 15 | 2026-11-20 | dates: 2026-11-20..2026-11-20 (1) | SUPPORT.md docs/best-practices.md \| mentioned (code span) in 1: CHANGELOG.md | rel 1, img 0, ext 0 | no |  |
| docs/executive-overview.md | doc | explanation | One-page executive summary with six figures | 42 | 2026-11-15 |  | README.md \| mentioned (code span) in 1: CHANGELOG.md | rel 1, img 6, ext 0 | no | frozen at run 20261113T180346Z (executive-overview:3); :9 '132 data checks, 131 passed' (now 145/145); :30 '$109M to $331M', '30-step path reaches $53M' vs README $52.6M; :40 next step 'Run the pipeline in GitHub Actions' already done (Nov 18) |
| docs/gap-fixes.md | doc | evidence | Gap register: FYTD fixes, rollover debt, source gaps, open roadmap gaps (Nov 19) | 52 | 2026-11-20 | dates: 2026-11-19..2027-06-30 (3); future: 2027-06-30 | README.md \| mentioned (code span) in 2: CHANGELOG.md docs/repo-health/pull-requests.md | 0 | no | gap-fixes:24 'next pipeline run (scheduled December 3)' - date passed, outcome unrecorded; refs wiki/PR #31 status 'pending' |
| docs/mcp.md | doc | how-to | MCP server (src/mcp) setup, tools, guardrails, example transcript | 400 | 2026-11-10 | versions: 2.3.0; dates: 2026-08-10..2026-11-10 (4) | - \| mentioned (code span) in 4: README.md docs/LAUNCH_CHECKLIST.md docs/roadmap.md mcp_server/README.md | rel 1, img 0, ext 1 | yes | orphan; example transcript from run 20261109T154457Z (historical, acceptable) |
| docs/portfolio-recommendations.md | doc | explanation | Nov 2 portfolio/engineering recommendations | 60 | 2026-11-06 | dates: 2026-11-02..2026-11-02 (1) | - | 0 | yes | historical (Nov 2) but unlabeled: recommends MIT licence (:49, now proprietary), adding CHANGELOG/CITATION/lockfile/notebook (all done) |
| docs/portfolio-rubric.md | doc | evidence | Visualization rubric + Vendors-tab scores (Nov 4) | 28 | 2026-11-06 | dates: 2026-11-04..2026-11-04 (1) | - \| mentioned (code span) in 1: docs/roadmap.md | 0 | yes | orphan; dated evidence |
| docs/recommendations.md | doc | explanation | Six recommendations: data and build | 14 | 2026-11-06 |  | - | 0 | yes | recommendations:8 '18 items' vs README:34 '17 items (plus DGS estimate)' (wording); :11 match counts as of Nov 4 |
| docs/refresh-plan.md | runbook | how-to | Global refresh plan: events, tiers T1-T8, asset log, runbooks | 99 | 2026-11-19 | dates: 2026-11-19..2026-11-19 (1) | README.md docs/repo-inventory.md \| mentioned (code span) in 1: CHANGELOG.md | rel 1, img 0, ext 0 | no | refresh-plan:24,65,81,93 '143 checks' (145); :68 D5 '62 marts' marked current (63); status column 'Nov 19, 2026' |
| docs/repo-inventory.md | doc | reference | Numbered inventory of every file with refresh owner | 352 | 2026-11-19 | versions: 3.2.0 3.4.1 3.4.2 3.4.3 3.4.4 3.4.5 3.5.1 3.6.1 3.6.2 3.6.3 3.6.4 3.6.5 v1 v3 v3.1; dates: 2026-11-19..2026-11-19 (1) | README.md docs/refresh-plan.md \| mentioned (code span) in 1: CHANGELOG.md | rel 1, img 0, ext 0 | no | repo-inventory:3 'as of main@c0f7484 (Nov 19), 620 files in 46 dirs' (HEAD 4ab636b: 651 tracked files); :33 'CITATION version 3.2.0' (4.0.0); :83 docs '16 files' omits LAUNCH_CHECKLIST, gap-fixes, refresh-plan, repo-inventory; :220 reference '30 files' omits year_coverage.csv; :278 '62 marts'; :259 site_data '78 files'; :262 site_data description copy-pasted 'Server entry point (wraps src/mcp/)'; :295 '143 today'; no docs/reconciliation/fy_audit.md or fy_alignment.csv |
| docs/repo-settings.md | doc | how-to | Admin checklist for repo settings that cannot be committed | 15 | 2026-11-19 | versions: v1 v2 v3; dates: 2026-11-13..2026-11-17 (2) | - \| mentioned (code span) in 3: docs/LAUNCH_CHECKLIST.md docs/repo-inventory.md docs/roadmap.md | rel 0, img 0, ext 2 | yes | orphan |
| docs/roadmap.md | doc | governance | Phases, comparison matrix, gap backlog, decision record D1-D15, Phase 7 plan | 283 | 2026-11-18 | versions: 3.1.0 3.2.0 3.5.0 4.3.0 v1 v2 v3 v3.1 v3.2 v4; dates: 2026-01-26..2026-12-03 (14) | README.md \| mentioned (code span) in 3: SUPPORT.md docs/asset-map.md docs/data-governance.md | rel 2, img 0, ext 12 | no | no v4.0 / Nov 20 entry; roadmap:13 + :225 'first scheduled run Dec 3' (passed); :208 D5 'scheduled and CI extracts stop without [token]' superseded (revised Nov 17 per repo-settings.md:11); :212 D9 'Open: approves testing on v2' (v3 is live); :47 'five state datasets' |
| docs/strategy-v3.1.md | doc | explanation | v3.1 audit-depth strategy (Nov 14) | 23 | 2026-11-16 | versions: v3 v3.1; dates: 2026-10-28..2026-11-14 (2) | docs/roadmap.md \| mentioned (code span) in 1: CHANGELOG.md | 0 | no | dated, labelled v3.1; acceptable as historical |

### docs/models/ (12)

| path | type | diátaxis | purpose | lines | last commit | versions / dates cited | inbound | outbound | orphan | stale flags |
|---|---|---|---|---|---|---|---|---|---|---|
| docs/models/anomaly.md | model-card | reference | Isolation-forest anomaly flags + review queue | 31 | 2026-11-13 |  | - (dir link docs/models/ from README.md) \| mentioned (code span) in 1: docs/repo-inventory.md | 0 | yes | orphan (dir link only); :30 'First build (Nov 2026)' counts, no current registry figure (README:70 '27% of flags also found by a rule') |
| docs/models/challenger.md | model-card | reference | LightGBM quantile challenger + statewide corridor | 60 | 2026-11-16 | dates: 2026-11-15..2026-11-16 (2) | docs/models/forecast.md \| mentioned (code span) in 3: CHANGELOG.md docs/repo-inventory.md docs/roadmap.md | rel 1, img 0, ext 1 | no | challenger:30 and :41 'Measured coverage/Result: pending the next pipeline run' but README:65 reports 73% vs 43% calibrated coverage |
| docs/models/clustering.md | model-card | reference | K-Means agency spending-mix peer groups | 24 | 2026-11-13 |  | - (dir link docs/models/ from README.md) \| mentioned (code span) in 1: docs/repo-inventory.md | 0 | yes | orphan; no quantitative results (README:68 silhouette 0.31, k=3 not in card) |
| docs/models/forecast.md | model-card | reference | Focus-area spending forecasts, ranges, calibration | 109 | 2026-11-15 | dates: 2026-11-07..2026-11-15 (2) | docs/models/challenger.md \| mentioned (code span) in 3: docs/models/recommendations.md docs/repo-inventory.md docs/roadmap.md | rel 1, img 0, ext 14 | no | forecast:56 'one pooled factor 1.63' contradicts README:64 'per-horizon factors' |
| docs/models/grant_clusters.md | model-card (retired) | reference | RETIRED Nov 13: grant program families (K-Means) | 38 | 2026-11-13 | versions: v2 v3; dates: 2026-11-13..2026-11-13 (1) | - (dir link docs/models/ from README.md) \| mentioned (code span) in 2: docs/repo-inventory.md docs/roadmap.md | rel 1, img 0, ext 0 | yes | retired but still counted in README:263 '12 cards' and CHANGELOG:99 'all 12 model cards'; code removed |
| docs/models/grant_groups.md | model-card | reference | Grant groups / overlap leads (embeddings + agglomerative) | 76 | 2026-11-10 | versions: v2; dates: 2026-11-09..2026-11-09 (1) | docs/models/grant_clusters.md \| mentioned (code span) in 2: docs/data-governance.md docs/repo-inventory.md | 0 | no | orphan (dir link); results from Nov 9 extract |
| docs/models/opportunities.md | model-card | reference | Opportunity detectors, bid list, detector backtest | 121 | 2026-11-19 | dates: 2026-11-07..2026-11-15 (3) | - (dir link docs/models/ from README.md) \| mentioned (code span) in 3: docs/data-governance.md docs/repo-inventory.md docs/roadmap.md | 0 | yes | opportunities:121 'Results: pending the next pipeline run' for extended backtest, while README:69 reports 76% vs 5% |
| docs/models/payee_classifier.md | model-card | reference | TF-IDF+LR payee type classifier (not promoted) | 62 | 2026-11-10 | dates: 2026-11-09..2026-11-10 (2) | - (dir link docs/models/ from README.md) \| mentioned (code span) in 2: docs/data-governance.md docs/repo-inventory.md | 0 | yes | orphan (dir link); results Nov 9 run |
| docs/models/payment_screen.md | model-card | reference | Duplicate/split payment screen, source issues | 99 | 2026-11-20 | dates: 2026-11-09..2026-11-10 (2) | - (dir link docs/models/ from README.md) \| mentioned (code span) in 2: docs/data-governance.md docs/repo-inventory.md | 0 | yes | payment_screen:85 generated 'Measured confirmation rate 8.0% (2 of 25)' contradicts :58 'honest lever is 0', data-governance.md:149 'Not measurable ... NULL' and README:200 |
| docs/models/recommendations.md | model-card | reference | Six recommendations and path to $50M | 46 | 2026-11-07 | dates: 2026-11-07..2026-11-07 (1) | - (dir link docs/models/ from README.md) \| mentioned (code span) in 3: docs/recommendations.md docs/repo-inventory.md docs/roadmap.md | rel 0, img 0, ext 3 | yes | recommendations(model):10,18,28 '28 steps to $50.2M; $41.4M-$59.0M', :26 'about 10% has payment evidence' vs README:35 '$52.6M ($42.6M-$64.2M), about 14%' |
| docs/models/revenue.md | model-card | reference | General Fund revenue forecast | 39 | 2026-11-15 | dates: 2026-11-15..2026-11-15 (1) | - (dir link docs/models/ from README.md) \| mentioned (code span) in 1: docs/repo-inventory.md | 0 | yes | revenue:39 'measured figures are pending the next pipeline run'; no quantitative results in card (README:66 MASE 0.94 vs 1.38) |
| docs/models/savings.md | model-card | reference | GMI reported savings vs payments checks | 57 | 2026-11-06 | dates: 2026-01-26..2026-11-07 (2) | - (dir link docs/models/ from README.md) \| mentioned (code span) in 3: docs/models/recommendations.md docs/repo-inventory.md docs/roadmap.md | 0 | yes | results table is 'November 7, 2026 build' (savings:19), not regenerated |

### docs/parity/ (7)

| path | type | diátaxis | purpose | lines | last commit | versions / dates cited | inbound | outbound | orphan | stale flags |
|---|---|---|---|---|---|---|---|---|---|---|
| docs/parity/README.md | doc | evidence | Parity gates vs legacy pipeline; Nov 9 results | 28 | 2026-11-09 | dates: 2026-11-09..2026-11-09 (1) | - \| mentioned (code span) in 1: docs/repo-inventory.md | 0 | yes | orphan; '44-file export' historical (now 84) |
| docs/parity/differences.csv | evidence-table | evidence | Phase 4 parity differences | 180 | 2026-11-06 |  | - \| mentioned (code span) in 1: docs/repo-inventory.md | 0 | yes |  |
| docs/parity/explanations.csv | evidence-table | evidence | Phase 4 explanations (hand) | 10 | 2026-11-06 | dates: 2026-11-04..2026-11-04 (1) | - \| mentioned (code span) in 2: docs/repo-inventory.md docs/roadmap.md | 0 | yes |  |
| docs/parity/published_differences.csv | evidence-table | evidence | Phase 5 published diffs | 326 | 2026-11-10 | dates: 2026-10-07..2026-11-09 (2) | - \| mentioned (code span) in 1: docs/repo-inventory.md | 0 | yes |  |
| docs/parity/published_explanations.csv | evidence-table | evidence | Phase 5 explanations (hand) | 21 | 2026-11-10 | dates: 2026-11-04..2026-11-10 (4) | - \| mentioned (code span) in 1: docs/repo-inventory.md | 0 | yes |  |
| docs/parity/published_summary.csv | evidence-table | evidence | Phase 5 per-file summary | 54 | 2026-11-10 |  | - \| mentioned (code span) in 1: docs/repo-inventory.md | 0 | yes |  |
| docs/parity/summary.csv | evidence-table | evidence | Phase 4 summary (export gate input) | 22 | 2026-11-06 |  | - \| mentioned (code span) in 2: docs/checks.md docs/repo-inventory.md | 0 | yes |  |

### docs/reconciliation/ (7)

| path | type | diátaxis | purpose | lines | last commit | versions / dates cited | inbound | outbound | orphan | stale flags |
|---|---|---|---|---|---|---|---|---|---|---|
| docs/reconciliation/budget_stage_labels.csv | evidence-table | evidence | Portal stage labels vs confirmed stages | 12 | 2026-11-06 |  | - \| mentioned (code span) in 1: docs/repo-inventory.md | 0 | yes |  |
| docs/reconciliation/by_year.csv | evidence-table | evidence | API vs website downloads by year | 60 | 2026-11-19 |  | - \| mentioned (code span) in 1: docs/repo-inventory.md | 0 | yes |  |
| docs/reconciliation/crosschecks_2026-11-09.csv | evidence-table | evidence | Dated State-site cross-checks | 10 | 2026-11-09 | dates: 2026-11-09..2026-11-09 (1) | - \| mentioned (code span) in 1: docs/repo-inventory.md | 0 | yes |  |
| docs/reconciliation/crosschecks_2026-11-10.csv | evidence-table | evidence | Dated State-site cross-checks | 8 | 2026-11-10 | dates: 2026-11-10..2026-11-10 (1) | - \| mentioned (code span) in 3: docs/data-governance.md docs/models/payment_screen.md docs/repo-inventory.md | 0 | yes |  |
| docs/reconciliation/fy_alignment.csv | evidence-table | evidence | Budget/actual/payments by FY (fy_audit) | 21 | 2026-11-19 |  | - \| mentioned (code span) in 1: CHANGELOG.md | 0 | yes |  |
| docs/reconciliation/fy_audit.md | generated report | evidence | Fiscal-year audit (make fy-audit): calendar, export ranges, docs scan | 109 | 2026-11-20 | versions: v4 | - | 0 | yes | orphan; doc scan checks FY periods only, so passes despite stale counts |
| docs/reconciliation/summary.csv | evidence-table | evidence | make reconcile summary | 5 | 2026-11-19 |  | - \| mentioned (code span) in 2: docs/mcp.md docs/repo-inventory.md | 0 | yes |  |

### docs/reviews/ (1)

| path | type | diátaxis | purpose | lines | last commit | versions / dates cited | inbound | outbound | orphan | stale flags |
|---|---|---|---|---|---|---|---|---|---|---|
| docs/reviews/payment_screen_review_sheet.csv | review-sheet | evidence | 25 payment leads for human decision (her_decision) | 26 | 2026-11-20 |  | - \| mentioned (code span) in 4: README.md docs/data-governance.md docs/models/payment_screen.md docs/repo-inventory.md | 0 | yes | all 25 decisions blank (README:289 review pending) |

### docs/schemas/ (7)

| path | type | diátaxis | purpose | lines | last commit | versions / dates cited | inbound | outbound | orphan | stale flags |
|---|---|---|---|---|---|---|---|---|---|---|
| docs/schemas/catalog_snapshot.json | schema | reference | Source schema snapshot (drift baseline) | 1037 | 2026-11-20 | dates: 2024-06-30..2026-02-11 (3) | - \| mentioned (code span) in 2: docs/data-governance.md docs/repo-inventory.md | 0 | yes |  |
| docs/schemas/check_coverage.csv | schema | reference | Check catalogue (145 rows) | 146 | 2026-11-20 | dates: 2026-11-10..2026-11-10 (1) | - \| mentioned (code span) in 1: docs/repo-inventory.md | 0 | yes |  |
| docs/schemas/dashboard_columns.csv | schema | reference | Dashboard column dictionary | 735 | 2026-11-19 |  | - \| mentioned (code span) in 2: docs/parity/README.md docs/repo-inventory.md | 0 | yes |  |
| docs/schemas/drift_history.csv | schema | reference | Schema drift log | 2 | 2026-11-09 |  | - \| mentioned (code span) in 3: docs/data-governance.md docs/refresh-plan.md docs/repo-inventory.md | 0 | yes |  |
| docs/schemas/lineage.csv | schema | reference | Table lineage | 429 | 2026-11-19 |  | - \| mentioned (code span) in 1: docs/repo-inventory.md | 0 | yes |  |
| docs/schemas/source_columns.csv | schema | reference | Source column dictionary | 86 | 2026-11-20 |  | - \| mentioned (code span) in 1: docs/repo-inventory.md | 0 | yes |  |
| docs/schemas/warehouse_columns.csv | schema | reference | Warehouse column dictionary | 1623 | 2026-11-20 | dates: 2026-11-10..2026-11-10 (1) | - \| mentioned (code span) in 1: docs/repo-inventory.md | 0 | yes |  |

### docs/research/ (3)

| path | type | diátaxis | purpose | lines | last commit | versions / dates cited | inbound | outbound | orphan | stale flags |
|---|---|---|---|---|---|---|---|---|---|---|
| docs/research/childcare-overpayments.md | research-note | evidence | MSDE child-care overpayments: what tracker can/cannot see | 61 | 2026-11-17 |  | docs/roadmap.md \| mentioned (code span) in 2: CHANGELOG.md docs/repo-inventory.md | rel 0, img 0, ext 5 | no | orphan except roadmap:147; dated Nov 2026 |
| docs/research/naics-and-emma.md | research-note | evidence | Phase 6 research: NAICS (#18), eMMA amendments (#19), Nov 9 | 162 | 2026-11-13 | versions: v1 v2 v2.0 v3 v4; dates: 2025-09-01..2026-11-09 (4) | docs/best-practices.md \| mentioned (code span) in 1: docs/repo-inventory.md | 0 | no | uses v2 decision-register numbering (#18/#19), not D-numbers |
| docs/research/walkthrough-review.md | research-note | evidence | Walkthrough review for Governor's office (Nov 18), rating 3.3/5 | 70 | 2026-11-18 | dates: 2026-11-18..2026-11-18 (1) | - \| mentioned (code span) in 3: CHANGELOG.md docs/repo-inventory.md docs/roadmap.md | rel 0, img 0, ext 20 | yes | orphan; reviewed at af975a3 |

### docs/figures/ (3)

| path | type | diátaxis | purpose | lines | last commit | versions / dates cited | inbound | outbound | orphan | stale flags |
|---|---|---|---|---|---|---|---|---|---|---|
| docs/figures/data_hierarchy.mmd | diagram-source | explanation | Mermaid: data hierarchy and gaps | 51 | 2026-11-06 |  | - \| mentioned (code span) in 1: docs/repo-inventory.md | 0 | yes | data_hierarchy.mmd:48 G3 'core.fact_fund keeps only agency (fixable)' - fixed per data-governance.md §6 ('now keeps unit and program'); last touched 2026-11-06 |
| docs/figures/pipeline.mmd | diagram-source | explanation | Mermaid: full pipeline diagram | 34 | 2026-11-20 |  | - \| mentioned (code span) in 1: docs/repo-inventory.md | 0 | yes |  |
| docs/figures/readme/pipeline.mmd | diagram-source | explanation | Mermaid: README pipeline (145 checks, 63 marts, 16 model modules) | 13 | 2026-11-20 |  | - \| mentioned (code span) in 1: docs/repo-inventory.md | 0 | yes | '16 model modules' vs 19 non-init modules in src/models (doc_facts/exec_walkthrough/metrics arguably not models) |

### reference/ (31)

| path | type | diátaxis | purpose | lines | last commit | versions / dates cited | inbound | outbound | orphan | stale flags |
|---|---|---|---|---|---|---|---|---|---|---|
| reference/audit_finding_programs.csv | reference-data | reference | Audit findings -> budget programs | 3 | 2026-11-17 |  | - \| mentioned (code span) in 3: CHANGELOG.md docs/research/childcare-overpayments.md docs/roadmap.md | 0 | yes |  |
| reference/audit_findings.csv | reference-data | reference | Audit/recoupment lifecycle register (public sources) | 3 | 2026-11-16 | dates: 2026-10-28..2026-10-28 (1) | - \| mentioned (code span) in 4: CHANGELOG.md docs/research/childcare-overpayments.md docs/roadmap.md docs/strategy-v3.1.md | 0 | yes |  |
| reference/baseline_quality.csv | reference-data | reference | Match-rate floors the pipeline must not fall below | 8 | 2026-11-06 | dates: 2026-10-28..2026-10-28 (1) | - | 0 | yes |  |
| reference/book_program_differences.csv | reference-data | reference | Program differences vs DBM books, with reasons | 14 | 2026-11-16 |  | - \| mentioned (code span) in 1: README.md | 0 | yes |  |
| reference/book_reconciliation.csv | reference-data | reference | DBM budget-book reconciliation figures | 16 | 2026-11-16 | dates: 2026-11-16..2026-11-16 (1) | - | 0 | yes |  |
| reference/budget_stage.csv | reference-data | reference | Confirmed stage per budget year | 12 | 2026-11-06 |  | - \| mentioned (code span) in 2: README.md docs/data-sources.md | 0 | yes |  |
| reference/claim_sources.csv | reference-data | reference | Sources for reported GMI savings figures (D15) | 4 | 2026-11-18 | dates: 2026-01-26..2026-11-18 (3) | - \| mentioned (code span) in 1: CHANGELOG.md | 0 | yes |  |
| reference/column_dictionary.csv | reference-data | reference | Column definitions feeding schemas | 832 | 2026-11-19 | dates: 2026-11-10..2026-11-10 (1) | - \| mentioned (code span) in 3: README.md SUPPORT.md docs/data-governance.md | 0 | yes |  |
| reference/controllable_rules.csv | reference-data | reference | What counts as controllable purchases | 18 | 2026-11-06 |  | - \| mentioned (code span) in 1: docs/data-governance.md | 0 | yes |  |
| reference/field_availability.csv | reference-data | reference | Audit-grade fields: public or not | 14 | 2026-11-16 |  | - \| mentioned (code span) in 1: README.md | 0 | yes |  |
| reference/focus_area_rules.csv | reference-data | reference | Focus-area assignment rules | 8 | 2026-11-06 |  | - \| mentioned (code span) in 1: docs/data-governance.md | 0 | yes |  |
| reference/function_exceptions.csv | reference-data | reference | Payment accounts without a budget function | 9 | 2026-11-06 |  | - | 0 | yes |  |
| reference/gf_revenue_history.csv | reference-data | reference | General Fund revenue history (revenue model) | 11 | 2026-11-13 | dates: 2024-09-13..2026-09-04 (3) | - \| mentioned (code span) in 3: docs/models/challenger.md docs/models/revenue.md docs/roadmap.md | 0 | yes |  |
| reference/gmi_public_page_claims.csv | reference-data | reference | 20 figures from Governor's GMI page (June 2026) | 21 | 2026-11-18 |  | - \| mentioned (code span) in 1: CHANGELOG.md | 0 | yes |  |
| reference/gmi_reported_savings.csv | reference-data | reference | Jan 26, 2026 report savings items with quotes | 19 | 2026-11-13 | dates: 2026-01-26..2026-01-26 (1) | - \| mentioned (code span) in 5: docs/data-governance.md docs/models/forecast.md docs/models/savings.md docs/recommendations.md ... | 0 | yes |  |
| reference/grantor_agency_aliases.csv | reference-data | reference | Grantor string -> agency alias map | 1945 | 2026-11-10 |  | - \| mentioned (code span) in 2: docs/data-governance.md docs/models/grant_groups.md | 0 | yes |  |
| reference/mfr_agency_map.csv | reference-data | reference | MFR plan files -> agency codes | 12 | 2026-11-06 |  | - | 0 | yes |  |
| reference/ola_findings.csv | reference-data | reference | OLA repeat findings per agency | 18 | 2026-11-13 | dates: 2024-02-28..2026-10-05 (16) | - \| mentioned (code span) in 3: docs/best-practices.md docs/research/childcare-overpayments.md docs/roadmap.md | 0 | yes |  |
| reference/payee_area_exclusions.csv | reference-data | reference | Payees excluded from focus areas | 4 | 2026-11-06 |  | - \| mentioned (code span) in 3: docs/data-governance.md docs/models/payment_screen.md docs/roadmap.md | 0 | yes |  |
| reference/payee_focus_area.csv | reference-data | reference | Payee -> focus area patterns | 7 | 2026-11-06 |  | - \| mentioned (code span) in 1: docs/data-governance.md | 0 | yes |  |
| reference/payee_labels_sample.csv | reference-data | reference | 400 hand-labelled payees (classifier eval) | 401 | 2026-11-10 |  | - \| mentioned (code span) in 3: README.md docs/data-governance.md docs/models/payee_classifier.md | 0 | yes |  |
| reference/payee_type_rules.csv | reference-data | reference | Payee type rules | 8 | 2026-11-13 | dates: 2026-11-13..2026-11-13 (1) | - \| mentioned (code span) in 3: docs/data-governance.md docs/models/payee_classifier.md docs/models/payment_screen.md | 0 | yes |  |
| reference/payment_agency_decisions.csv | reference-data | reference | Manual payment-agency mapping decisions | 5 | 2026-11-06 | dates: 2026-11-04..2026-11-04 (1) | - \| mentioned (code span) in 1: docs/roadmap.md | 0 | yes |  |
| reference/payment_agency_rules.csv | reference-data | reference | Payment agency name -> code rules | 22 | 2026-11-06 |  | - \| mentioned (code span) in 1: docs/models/grant_groups.md | 0 | yes |  |
| reference/site_totals.csv | reference-data | reference | State Open Finance site yearly totals | 32 | 2026-11-16 | dates: 2026-11-16..2026-11-16 (1) | - | 0 | yes |  |
| reference/source_notes.csv | reference-data | reference | Per-dataset source notes | 9 | 2026-11-10 | dates: 2026-11-09..2026-11-10 (2) | - \| mentioned (code span) in 3: README.md docs/LAUNCH_CHECKLIST.md docs/data-governance.md | 0 | yes |  |
| reference/stage_evidence.csv | reference-data | reference | Evidence for stage relabels (DBM Volume 2) | 5 | 2026-11-07 |  | - \| mentioned (code span) in 1: docs/roadmap.md | 0 | yes |  |
| reference/state_plan_map.csv | reference-data | reference | Agency -> State Plan priority | 52 | 2026-11-13 |  | - \| mentioned (code span) in 1: docs/best-practices.md | 0 | yes |  |
| reference/vendor_families.csv | reference-data | reference | Vendor family groupings | 34 | 2026-11-06 |  | - \| mentioned (code span) in 1: docs/strategy-v3.1.md | 0 | yes |  |
| reference/vendor_normalization.csv | reference-data | reference | Payee name normalisation steps | 5 | 2026-11-06 |  | - | 0 | yes |  |
| reference/year_coverage.csv | reference-data | reference | Year-coverage guard registry (4.0.0) | 46 | 2026-11-20 | dates: 2026-11-09..2026-11-09 (1) | - \| mentioned (code span) in 2: CHANGELOG.md README.md | 0 | yes | missing from docs/repo-inventory.md (§9 lists 30 files) and from data-governance.md |

### notebooks/ (2)

| path | type | diátaxis | purpose | lines | last commit | versions / dates cited | inbound | outbound | orphan | stale flags |
|---|---|---|---|---|---|---|---|---|---|---|
| notebooks/walkthrough.html | notebook-render | tutorial | Rendered walkthrough page | 3172 | 2026-11-18 | dates: 2025-07-01..2026-11-18 (10) | - \| mentioned (code span) in 2: CHANGELOG.md docs/research/walkthrough-review.md | 0 | yes | same as .ipynb: run 20261113T180346Z |
| notebooks/walkthrough.ipynb | notebook | tutorial | Walkthrough of the evidence from published tables (executed) | 4079 | 2026-11-18 | dates: 2026-08-10..2026-11-13 (4) | README.md docs/executive-overview.md \| mentioned (code span) in 3: CHANGELOG.md docs/portfolio-recommendations.md docs/research/walkthrough-review.md | 0 | no | executed on run 20261113T180346Z ('Data as of 2026-11-13') while site_data is run 20261119T123559Z; predates 4.0.0 FYTD |

### legacy/ (2)

| path | type | diátaxis | purpose | lines | last commit | versions / dates cited | inbound | outbound | orphan | stale flags |
|---|---|---|---|---|---|---|---|---|---|---|
| legacy/MANIFEST.csv | manifest | evidence | Legacy files with size, rows, SHA-256 (82 files) | 83 | 2026-11-09 |  | - \| mentioned (code span) in 1: legacy/README.md | 0 | yes |  |
| legacy/README.md | doc | reference | Legacy baseline contents and parity-gate notes | 19 | 2026-11-09 | dates: 2026-11-04..2026-11-07 (2) | - | 0 | yes | orphan |

### mcp_server/ (1)

| path | type | diátaxis | purpose | lines | last commit | versions / dates cited | inbound | outbound | orphan | stale flags |
|---|---|---|---|---|---|---|---|---|---|---|
| mcp_server/README.md | doc | how-to | Earlier 3-tool MCP server + Postgres loader (deprecated note Nov 18) | 58 | 2026-11-18 | dates: 2026-11-18..2026-11-18 (1) | - | rel 0, img 0, ext 1 | yes | orphan; mcp_server/README:3 server slated for retirement since Nov 18 (roadmap:228) but still shipped; title cites 'decision register #15 and #12' (v2 numbering; D15 now means reported-claims headline) |

### tests/ (1)

| path | type | diátaxis | purpose | lines | last commit | versions / dates cited | inbound | outbound | orphan | stale flags |
|---|---|---|---|---|---|---|---|---|---|---|
| tests/fixtures/soda/README.md | doc | reference | Recorded SODA fixtures layout | 31 | 2026-11-13 | dates: 2026-11-09..2026-11-09 (1) | - | 0 | yes | orphan |

### site_data/ (2)

| path | type | diátaxis | purpose | lines | last commit | versions / dates cited | inbound | outbound | orphan | stale flags |
|---|---|---|---|---|---|---|---|---|---|---|
| site_data/manifest.csv | manifest | evidence | Export manifest (83 tables, rows, changed) | 84 | 2026-11-20 |  | - \| mentioned (code span) in 1: docs/LAUNCH_CHECKLIST.md | 0 | yes |  |
| site_data/snapshot.json | manifest | evidence | Snapshot stamp (export 20261119T123559Z, 84 files) | 5 | 2026-11-20 |  | - \| mentioned (code span) in 1: docs/refresh-plan.md | 0 | yes |  |

### docs/repo-health/ (1)

| path | type | diátaxis | purpose | lines | last commit | versions / dates cited | inbound | outbound | orphan | stale flags |
|---|---|---|---|---|---|---|---|---|---|---|
| docs/repo-health/pull-requests.md | doc | how-to | PR/branch policy recommendation + Dec 9 triage (repo-health audit) | 53 | 2026-12-09 | versions: v4 v4.0 v4.0.0; dates: 2026-12-09..2026-12-09 (1) | - | rel 1, img 0, ext 7, BROKEN 1 | yes | ADDED MID-AUDIT in commit a97e628 (2026-12-09, branch claude/ecstatic-hopper-okl6j8, after the 4ab636b baseline); pull-requests:3 links AUDIT-2026-12-09.md which does not exist (broken); orphan |

## 4. Link graph (Markdown to Markdown relative links)

Solid arrows are file links. The dashed arrow is README's directory link to `docs/models/`. Grey nodes have no inbound link. GitHub-UI-relative links (SUPPORT, CODE_OF_CONDUCT) are left out because they do not resolve to files.

```mermaid
graph LR
  n0[".github/pull_request_template.md"]
  n1["CHANGELOG.md"]
  n2["CODE_OF_CONDUCT.md"]
  n3["CONTRIBUTING.md"]
  n4["GOVERNANCE.md"]
  n5["README.md"]
  n6["SECURITY.md"]
  n7["SUPPORT.md"]
  n8["d/LAUNCH_CHECKLIST.md"]
  n9["d/asset-map.md"]
  n10["d/best-practices.md"]
  n11["d/briefs.md"]
  n12["d/checks.md"]
  n13["d/data-governance.md"]
  n14["d/data-sources.md"]
  n15["d/executive-overview.md"]
  n16["d/gap-fixes.md"]
  n17["d/mcp.md"]
  n18["docs/models/ (dir)"]
  n19["d/models/anomaly.md"]
  n20["d/models/challenger.md"]
  n21["d/models/clustering.md"]
  n22["d/models/forecast.md"]
  n23["d/models/grant_clusters.md"]
  n24["d/models/grant_groups.md"]
  n25["d/models/opportunities.md"]
  n26["d/models/payee_classifier.md"]
  n27["d/models/payment_screen.md"]
  n28["d/models/recommendations.md"]
  n29["d/models/revenue.md"]
  n30["d/models/savings.md"]
  n31["d/parity/README.md"]
  n32["d/portfolio-recommendations.md"]
  n33["d/portfolio-rubric.md"]
  n34["d/recommendations.md"]
  n35["d/reconciliation/fy_audit.md"]
  n36["d/refresh-plan.md"]
  n37["d/repo-health/pull-requests.md"]
  n38["d/repo-inventory.md"]
  n39["d/repo-settings.md"]
  n40["d/research/childcare-overpayments.md"]
  n41["d/research/naics-and-emma.md"]
  n42["d/research/walkthrough-review.md"]
  n43["d/roadmap.md"]
  n44["d/strategy-v3.1.md"]
  n45["legacy/README.md"]
  n46["mcp_server/README.md"]
  n47["tests/fixtures/soda/README.md"]
  n3 --> n7
  n4 --> n1
  n5 --> n6
  n5 --> n12
  n5 --> n13
  n5 --> n15
  n5 --> n16
  n5 -.-> n18
  n5 --> n36
  n5 --> n38
  n5 --> n43
  n7 --> n3
  n7 --> n6
  n7 --> n14
  n10 --> n1
  n10 --> n2
  n10 --> n4
  n10 --> n13
  n10 --> n14
  n10 --> n41
  n14 --> n13
  n17 --> n13
  n20 --> n22
  n22 --> n20
  n23 --> n24
  n36 --> n38
  n38 --> n36
  n43 --> n40
  n43 --> n44
  classDef orphan fill:#eee,stroke:#999,color:#555
  classDef hub fill:#e8f1fc,stroke:#2a78d6
  class n0,n8,n9,n10,n11,n17,n19,n21,n23,n25,n26,n27,n28,n29,n30,n31,n32,n33,n34,n35,n37,n39,n42,n45,n46,n47 orphan
  class n5 hub
```

README.md is the only hub. It links 9 Markdown/dir targets (SECURITY.md, docs/checks.md, docs/data-governance.md, docs/executive-overview.md, docs/gap-fixes.md, docs/models, docs/refresh-plan.md, docs/repo-inventory.md, docs/roadmap.md) and receives no links. Other doc-to-doc links: CONTRIBUTING.md to SUPPORT.md; GOVERNANCE.md to CHANGELOG.md; SUPPORT.md to CONTRIBUTING.md, SECURITY.md, docs/data-sources.md; docs/best-practices.md to CHANGELOG.md, CODE_OF_CONDUCT.md, GOVERNANCE.md, docs/data-governance.md, docs/data-sources.md, docs/research/naics-and-emma.md; docs/data-sources.md to docs/data-governance.md; docs/mcp.md to docs/data-governance.md; docs/models/challenger.md to docs/models/forecast.md; docs/models/forecast.md to docs/models/challenger.md; docs/models/grant_clusters.md to docs/models/grant_groups.md; docs/refresh-plan.md to docs/repo-inventory.md; docs/repo-inventory.md to docs/refresh-plan.md; docs/roadmap.md to docs/research/childcare-overpayments.md, docs/strategy-v3.1.md.

## 5. reference/*.csv provenance

"Source URL" means at least one https URL in the file. "Retrieval/as-of date" means a column such as `as_of`, `retrieved`, `checked_on`, `date` or `document_date`. "§6" means the file is listed in data-governance.md §6 "Reference data change control" (lines 100-124). Rows are data rows, excluding the header.

| file | has source URL? | has retrieval/as-of date? | in data-governance.md §6? | rows | note |
|---|---|---|---|---|---|
| reference/audit_finding_programs.csv | no | no | no (not mentioned anywhere) | 2 | Links to audit_findings by id |
| reference/audit_findings.csv | yes (`source_url`) | yes (`document_date`, `as_of`) | no (not mentioned anywhere) | 2 |  |
| reference/baseline_quality.csv | no (text `source`) | partial (date in text: "Oct 28 2026") | yes | 7 |  |
| reference/book_program_differences.csv | no (text `source`: book edition) | no | no (not mentioned anywhere) | 13 |  |
| reference/book_reconciliation.csv | yes (`url`) | yes (`checked_on`) | no (not mentioned anywhere) | 15 |  |
| reference/budget_stage.csv | no (text `source`: host names) | no | yes | 11 | Evidence URLs live in stage_evidence.csv |
| reference/claim_sources.csv | yes (`url`) | yes (`document_date`, `as_of`, `retrieved`) | no (not mentioned anywhere) | 3 | Model row for provenance |
| reference/column_dictionary.csv | n/a (definitions) | no | yes | 831 |  |
| reference/controllable_rules.csv | no | no | yes | 17 |  |
| reference/field_availability.csv | no | no | no (not mentioned anywhere) | 13 |  |
| reference/focus_area_rules.csv | no | no | yes | 7 |  |
| reference/function_exceptions.csv | no | no | yes | 8 |  |
| reference/gf_revenue_history.csv | yes (`source_url`) | partial (dates in `note`, 7 rows) | no (not mentioned anywhere) | 10 |  |
| reference/gmi_public_page_claims.csv | no (via claim_sources) | no (via claim_sources) | no (not mentioned anywhere) | 20 | Quote per row; source is resolved only by join |
| reference/gmi_reported_savings.csv | yes (`source_url`, page, quote) | no column (source dated Jan 26, 2026) | yes | 18 |  |
| reference/grantor_agency_aliases.csv | no (`evidence` text) | no | no (mentioned elsewhere) | 1,944 | 1,944 rows |
| reference/mfr_agency_map.csv | no | no | yes | 11 |  |
| reference/ola_findings.csv | yes (`report_url`) | document date only (`report_date`) | no (not mentioned anywhere) | 17 |  |
| reference/payee_area_exclusions.csv | no | no | no (mentioned elsewhere) | 3 |  |
| reference/payee_focus_area.csv | no | no | yes | 6 |  |
| reference/payee_labels_sample.csv | n/a (labels) | no (label date only in model card) | no (mentioned elsewhere) | 400 | `her_label` review pending |
| reference/payee_type_rules.csv | no | no | yes | 7 |  |
| reference/payment_agency_decisions.csv | partial (1 of 4 rows) | yes (`date`, `decided_by`) | yes | 4 |  |
| reference/payment_agency_rules.csv | no | no | yes | 21 |  |
| reference/site_totals.csv | yes (`url`) | yes (`checked_on`) | no (not mentioned anywhere) | 31 |  |
| reference/source_notes.csv | no | yes (`checked_on`, `checked_by`) | no (mentioned elsewhere) | 8 |  |
| reference/stage_evidence.csv | yes (`evidence_url`) | no | no (not mentioned anywhere) | 4 |  |
| reference/state_plan_map.csv | yes (`citation_url`) | no | no (not mentioned anywhere) | 51 |  |
| reference/vendor_families.csv | no | no | yes | 33 |  |
| reference/vendor_normalization.csv | no | no | yes | 4 |  |
| reference/year_coverage.csv | n/a (registry) | no | no (not mentioned anywhere) | 45 | Added 4.0.0; also missing from repo-inventory |

Totals: 10 of 31 have a source URL (plus 1 partial). 7 have a retrieval, check or as-of date column (plus 3 partial, document-date only or indirect). **14 of 31 are in §6**. 17 are not, and 11 of those are not mentioned anywhere in data-governance.md: the audit register, book and site reconciliation, claims, OLA, state plan, stage evidence, field availability, gf_revenue_history, year_coverage and audit_finding_programs. README:175 says "Every mapping and decision in a reviewed file with its reason and source", but 15 rule files have neither a URL nor a date.

## 6. Model-card completeness (Mitchell et al. 2019 sections)

Y = present, P = partial, N = absent. Section names are mapped to each card's own headings: "What it does" counts as intended use, "Limits" as caveats, "Inputs/Data/Features" as training data, "Validation/Backtest/Evaluation set" as evaluation data.

| card | intended use | factors | metrics | evaluation data | training data | quantitative analyses | ethical considerations | caveats | score /8 (P=0.5) |
|---|---|---|---|---|---|---|---|---|---|
| anomaly.md | Y | P (vendor vs budget grain) | P (flag share, rule overlap; no precision) | P (constructed cases only) | Y | P (first-build counts, Nov 2026) | N | Y | 4.5 |
| challenger.md | Y | P (per series; adopted share) | Y (MASE, coverage) | Y (origins FY2022-24) | Y (lagged features) | P (calibrated coverage "pending") | N | Y | 5.5 |
| clustering.md | Y | N | P (silhouette named, no value) | N | Y | N | N | Y | 3 |
| forecast.md | Y | Y (per area, per horizon) | Y (MASE, coverage, interval score) | Y | Y | Y | N | Y | 7 |
| grant_clusters.md (RETIRED) | Y | N | N | N | Y | N | N | Y | 3 |
| grant_groups.md | Y | P (threshold sensitivity) | Y (top-20 precision) | Y (hand check) | Y | Y | P (lead is not a finding) | Y | 7 |
| opportunities.md | Y | P (by detector) | Y (persistence, lift) | Y (as-of backtest) | Y | P (extended backtest "pending") | P (leads not savings) | Y | 6.5 |
| payee_classifier.md | Y | Y (per-class F1) | Y (accuracy, macro F1) | Y (400 labelled) | Y (61,294 rule labels) | Y | Y (person names never published; single annotator) | Y | 8 |
| payment_screen.md | Y | P (by year, rule, confidence) | P (confirmation rate contested) | P (data-only evidence review) | n/a (rules) | Y | P ("screen, not an audit"; no privacy note) | Y | 5.5 |
| recommendations.md | Y | P | N | N | P | P (stale path figures) | P (conditional headline) | Y | 4 |
| revenue.md | Y | N | Y (MASE) | Y (origins FY2021-25) | Y (sourced history) | N (no figures; "pending") | N | Y | 5 |
| savings.md | Y | P | P (status rule) | Y (FY2025 vs FY2026) | n/a | Y (Nov 7 build) | P ("How to read this fairly") | Y | 6 |

Common gaps: **ethical considerations** are absent from 6 of 12 cards. This matters most for anomaly, payment_screen and opportunities, whose outputs name vendors and agencies. **Factors** are absent or partial in 10. Only `forecast.md` and `payee_classifier.md` come close to complete. No card has a version, date-of-card or owner header (Mitchell "model details"), and none links to its registry row. 4 cards (challenger, revenue, opportunities, recommendations) contradict or lag the README methods table. The `facts:` blocks generated by doc_facts.py exist only in payment_screen and opportunities.

## 7. Proposed `docs/README.md` (Diátaxis index)

Proposed content, not written to the repo. Paths are relative to `docs/`, and each link was checked to resolve. It links every Markdown doc plus the key non-Markdown evidence folders.

````markdown
# Documentation index

Start with the [project README](../README.md). Every document in the repository is listed below, grouped by what you want to do ([Diátaxis](https://diataxis.fr/)). Dated documents keep their date; anything marked *historical* records a past decision and is not current guidance.

## Tutorials: learn by following along
- [Walkthrough notebook](../notebooks/walkthrough.ipynb) ([rendered](../notebooks/walkthrough.html)): the evidence end to end from the published tables.
- [Executive overview](executive-overview.md): one page, six figures.

## How-to guides: get a task done
- [Run the MCP server and connect a client](mcp.md)
- [Refresh the data and the site (global refresh plan and runbooks)](refresh-plan.md)
- [Release checklist (green launch)](LAUNCH_CHECKLIST.md)
- [Apply repository settings (admin checklist)](repo-settings.md)
- [Legacy MCP server and Postgres loader](../mcp_server/README.md) (*deprecated*; use [mcp.md](mcp.md))
- [Contribute a change](../CONTRIBUTING.md) · [Get support](../SUPPORT.md)

## Reference: look something up
- Data: [Data sources](data-sources.md) · [Checks catalog](checks.md) · [Schemas](schemas/) · [Reference data (`reference/`)](../reference/)
- Model cards: [Forecast](models/forecast.md) · [Challenger](models/challenger.md) · [Revenue](models/revenue.md) · [Opportunities](models/opportunities.md) · [Savings](models/savings.md) · [Recommendations](models/recommendations.md) · [Payment screen](models/payment_screen.md) · [Payee classifier](models/payee_classifier.md) · [Grant groups](models/grant_groups.md) · [Clustering](models/clustering.md) · [Anomaly](models/anomaly.md) · *retired:* [Grant clusters](models/grant_clusters.md)
- [Agency briefs and guardrail](briefs.md)
- [Asset map](asset-map.md) ([CSV](asset-map.csv))
- [Repository inventory](repo-inventory.md)
- [Legacy baseline](../legacy/README.md) · [SODA test fixtures](../tests/fixtures/soda/README.md)
- [Changelog](../CHANGELOG.md) · [Citation](../CITATION.cff)

## Explanation: understand why
- [The six recommendations: data and build](recommendations.md)
- [v3.1 strategy: audit-grade data](strategy-v3.1.md)
- [Best practices, standards and references](best-practices.md)
- [Portfolio recommendations (Nov 2, 2026; *historical*)](portfolio-recommendations.md)

## Governance & evidence
- Governance: [Data governance](data-governance.md) · [Roadmap and decision record](roadmap.md) · [Project governance](../GOVERNANCE.md) · [Code of conduct](../CODE_OF_CONDUCT.md) · [Security](../SECURITY.md) · [License](../LICENSE)
- Gaps: [Gap fixes](gap-fixes.md)
- Reconciliation and parity: [Fiscal-year audit](reconciliation/fy_audit.md) · [Reconciliation tables](reconciliation/) · [Parity with the original pipeline](parity/README.md)
- Reviews: [Payment-screen review sheet](reviews/payment_screen_review_sheet.csv) · [Visualization rubric (Vendors tab, Nov 4)](portfolio-rubric.md)
- Repo health (Dec 9, 2026): [Pull requests and branches](repo-health/pull-requests.md)
- Research notes (dated): [Child care overpayments](research/childcare-overpayments.md) · [NAICS and eMMA](research/naics-and-emma.md) · [Walkthrough review](research/walkthrough-review.md)
````

Once this file exists, all 26 Markdown orphans have an inbound link. Also suggested: link it from README:299 and from the PR template, and add a test (like `tests/test_asset_map.py`) that fails when a `docs/**/*.md` file is missing from the index.

