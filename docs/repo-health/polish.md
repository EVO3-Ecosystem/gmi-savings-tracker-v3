# Polish review: tags, About section, README (Dec 9, 2026)

Part of the [repo-health audit](AUDIT-2026-12-09.md). These are suggestions only. Nothing in this file has been applied. Line numbers refer to `README.md` at `main` `da373ab`.

## 1. About section (repository sidebar)

Today the description, website and topics are all empty, `delete_branch_on_merge` is off, and the Wiki and Projects tabs are on but unused.

| Field | Suggested value |
|---|---|
| Description (350 characters max) | `Independent, audit-grade check of Maryland's Government Modernization Initiative savings, built only on State open data. Every figure reconciles to DBM budget books and Open Finance. Live FY2027 tracking, 145 data checks, validated forecasts and payment screens.` |
| Website | `https://gmi.goaiarchitect.com`, once the Pages custom domain is set. Until then, `https://evo3-ecosystem.github.io/gmi-savings-tracker-v3/` |
| Topics (20 maximum) | `open-data` `public-finance` `government-transparency` `maryland` `civic-tech` `data-science` `data-pipeline` `duckdb` `python` `socrata` `procurement-analytics` `anomaly-detection` `forecasting` `conformal-prediction` `model-cards` `data-governance` `reproducible-research` `github-pages` `mcp-server` `audit` |
| Include in home page | Releases ✔, Deployments ✔. Packages ✘ (none published) |
| Features | Discussions ✔ (already used). Wiki: turn off until PR #31 brings the wiki into `docs/`, or turn on and point it there. Projects: turn off unless you plan to use them |
| Social preview | Upload a 1280×640 crop of `docs/figures/readme/overview.png` (Settings → General → Social preview) |
| Pull requests | ✔ Automatically delete head branches. ✔ Allow squash merging as the default. Consider turning off merge commits so `main` stays linear |

Apply the description, website and topics with:

```bash
gh api -X PATCH repos/EVO3-Ecosystem/gmi-savings-tracker-v3 -f description="Independent, audit-grade check of Maryland's Government Modernization Initiative savings, built only on State open data. Every figure reconciles to DBM budget books and Open Finance. Live FY2027 tracking, 145 data checks, validated forecasts and payment screens." -f homepage="https://evo3-ecosystem.github.io/gmi-savings-tracker-v3/" -F delete_branch_on_merge=true -F has_projects=false
```

```bash
gh api -X PUT repos/EVO3-Ecosystem/gmi-savings-tracker-v3/topics -f "names[]=open-data" -f "names[]=public-finance" -f "names[]=government-transparency" -f "names[]=maryland" -f "names[]=civic-tech" -f "names[]=data-science" -f "names[]=data-pipeline" -f "names[]=duckdb" -f "names[]=python" -f "names[]=socrata" -f "names[]=procurement-analytics" -f "names[]=anomaly-detection" -f "names[]=forecasting" -f "names[]=conformal-prediction" -f "names[]=model-cards" -f "names[]=data-governance" -f "names[]=reproducible-research" -f "names[]=github-pages" -f "names[]=mcp-server" -f "names[]=audit"
```

## 2. Tags, releases and labels

1. **Tag `v4.0.0` at `4ab636b`** and publish a GitHub release with the CHANGELOG `[4.0.0]` section as its notes. This fixes the dead CHANGELOG compare link. This session was not allowed to push tags; run it yourself:

   ```bash
   git tag -a v4.0.0 4ab636bea7b22973b4ad29ef376a644f1e296b29 -m "Release 4.0.0: live tracking (FYTD), FY2010 history, year-coverage guard" && git push origin v4.0.0
   ```

2. **Mark the latest *code* release as "Latest".** The newest releases are the `data-*` exports. Publish them with `make_latest=false`, or mark them as pre-releases, so `v4.0.0` stays Latest.
3. **Add `.github/release.yml`** so auto-generated release notes are grouped by label: Data refresh, Features, Fixes, Docs, Dependencies.
4. **Add project labels** alongside the GitHub defaults: `data-refresh`, `pipeline`, `model`, `dashboard`, `reconciliation`, `governance`, `security`, `release`, and `phase-1` … `phase-8`. Have Dependabot apply `dependencies`. Use `data-refresh` to keep generated-data PRs separate (see [pull-requests.md](pull-requests.md)).
5. **Fix `pyproject.toml` `description`.** It still says "finds the next $50M". Reuse the About text, and add `keywords` matching `CITATION.cff`.
6. **Fix `CITATION.cff`:** change the title "GMI Savings Tracker v3" to "GMI Savings Tracker", and add `license:`, `repository-artifact` and a DOI once one exists (Zenodo can mint one per GitHub release).

## 3. README improvements

### Structure (305 lines today)

The README is rich but long, and the important facts are buried. Suggested order:

1. **Title, one-line value proposition and a version line.** For example: "Release 4.0.0 · data run Nov 19, 2026 · repository line v3". This replaces L5's "v3 is the current version".
2. **A badge row, generated rather than typed.** Move the "Columns documented" badge into the `<!-- facts:badges -->` block so it is generated. It currently reads 2,340 of 2,394; the true figure is 2,371 of 2,441.
3. **An "At a glance" table** of 6–8 key numbers, each with its as-of date and source file: savings path, leads, duplicate groups, FYTD, checks, reconciliation.
4. Screenshot, then Quickstart.
5. **A table of contents.** GitHub's auto-outline exists, but an explicit list helps on a 15-section page.
6. **Collapse the long sections** ("Data science: methods and validation", "Data", "How it works") into `<details>` blocks with one summary line each.
7. **New "Documentation" section** linking the proposed `docs/README.md` index ([document-map.md §7](document-map.md)). This clears the 26 orphan docs.
8. **New "Community and citation" section:** Contributing, Code of Conduct, Security, Support, Governance, plus a "Cite this" block from `CITATION.cff`. None of these are linked from the README today.

### Line-level fixes

| README line | Today | Change |
|---|---|---|
| L5 | "v3 is the current version" | "Release 4.0.0 is current; v3 is the repository line." Update the URL to `gmi.goaiarchitect.com` once it is live |
| L12 | Badge "2,340 of 2,394" | Generate it: 2,371 of 2,441 |
| L23, L191 | "544 tests" | "498 tests (545 with a local database)", or generate the figure |
| L50 | "figures from the Nov 13, 2026 run, not regenerated since" | Delete. The figures were regenerated in v4 and match the Nov 19 run |
| L64 | "per-horizon factors" | "a pooled factor (1.63), re-estimated every run", matching `docs/models/forecast.md:56` |
| L66 | Revenue MASE 1.38 | 1.37, matching the registry |
| L132 | "Counts are from the Nov 10, 2026 run" | "Nov 19, 2026 run" |
| L146 | "13 programs" | "13 program-years (12 programs)" |
| L166, L177 | 84 tables; 16 model modules | 83 tables (+ manifest); 19 modules |
| L181 | "2,340 documented" | 2,371 of 2,441 |
| L200 | "a confirmation rate is not measurable" | "2 of 25 reviewed leads confirmed (8%, Wilson 2–25%); review continues". Line L289 must agree with it |
| L231 | "All make targets" omits 9 | List every target, or generate the list from `make help` |
| L243–254 | Layout omits `mcp_server/`, `notebooks/`, `scripts/`, `.github/` | Add them. Mark `legacy/gst/page/` as the live dashboard source |
| L267–278 | Status table: no Phase 7, no Release 4.0.0 row | Add "7. BI as an application: open, metric registry done" and "Release 4.0.0 on GitHub: tag v4.0.0" |
| L277 | Monthly run "has not completed yet; needs a working Socrata token" | "Scheduled run succeeded Dec 4, 2026; no token needed. It does not publish yet; a data-refresh PR is still manual" |
| L292 | "first scheduled run Dec 3, 2026" | State the result, and the next run (Jan 3, 2027) |
| L294 | Portfolio demo link `goaiarchitect.com/demo/…` | Point it at `https://gmi.goaiarchitect.com` once the custom domain is live, so there is one canonical URL |
| L299 | "decisions D1–D9" | "D1–D15" |
| L303 | Licence | Add one sentence on the licence of the **derived** data (Hugging Face and the data releases), which is ambiguous today |

### Accessibility and visuals

- Alt text exists on every image. Keep it factual and give each screenshot its fiscal year, as L28 already does.
- `explorer.png` (Nov 17) predates v4. Regenerate it with `make readme-shots`.
- `pipeline_dark.png` and `pipeline_light.png` are already theme-aware. Use the same `<picture>` pattern for the overview screenshot.

## 4. Repository-wide polish

| Area | Suggestion |
|---|---|
| Root hygiene | Add `.editorconfig` and `.pre-commit-config.yaml` (ruff, end-of-file, trailing whitespace). `gmi_savings_tracker.egg-info/` exists locally; confirm it stays ignored |
| Docs naming | `docs/LAUNCH_CHECKLIST.md` is the only upper-case name; rename it to `launch-checklist.md`. Move superseded docs (`strategy-v3.1.md`, `portfolio-recommendations.md`, `recommendations.md`) to `docs/archive/` |
| Governance files | Rewrite `SECURITY.md` with private vulnerability reporting. Update `GOVERNANCE.md` from "v2" to the current version. Change `CODEOWNERS` from `@EVO3-Ecosystem` to `@snapaiarchitect`. Replace the GitHub-UI-relative links in `SUPPORT.md` and `CODE_OF_CONDUCT.md` with absolute URLs |
| PR template | Phases 1–8, a "Generated data changed? → separate data-refresh PR" box, and a size note |
| Folders | `legacy/` holds the live dashboard: move it to `site/`, or say so in `legacy/README.md`. Retire `mcp_server/` as decided Nov 18 |
| Freshness | Generate the counts in `docs/repo-inventory.md`, `docs/checks.md`, `docs/LAUNCH_CHECKLIST.md` and `docs/refresh-plan.md` from `doc_counts`, or delete them where they repeat the README |
| Model cards | Add a shared header (version · last run · owner) and the missing Mitchell et al. sections (ethics, factors) |
