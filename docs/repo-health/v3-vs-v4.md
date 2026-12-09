# D — v3 baseline vs v4.0.0: side-by-side (verified 2026-12-09)

Repo: EVO3-Ecosystem/gmi-savings-tracker-v3. Read-only audit. Local clone is **shallow** (`git rev-parse --is-shallow-repository` = true; 8 graft points), so local `rev-list --count` under-counts; true counts taken from the GitHub REST commits API (`Link: rel="last"` page with per_page=1).

## Raw evidence

| Check | Result |
|---|---|
| `rev-list --count` (shallow, local) | main 173, release/v4.0.0 172, v3.2.0 99, v3.1.0 93 — **not reliable (shallow)** |
| Commit count via REST API (full history) | **main 210**, **release/v4.0.0 209**, **v3.2.0 136** |
| `rev-list --left-right --count release...main` | `0 1` (release 0 ahead, 1 behind); API compare: main `ahead` by 1, behind 0 |
| The 1 commit | `4ab636b` "Release 4.0.0…" = merge commit (parents `c0f7484`, `ffa42f9`), PR #34 release/v4.0.0 → main, merged 2026-11-20T15:12:50Z |
| `git diff --stat ffa42f9 4ab636b` | **empty — identical trees** (both `b253579`). Release branch and main have the same content. |
| ffa42f9 | merge of PR #32 (feat/live-fytd-fy2010 → release/v4.0.0), 2026-11-20T15:08Z |
| `git log v3.2.0..4ab636b --oneline \| wc -l` | **74** (API compare v3.2.0...main: ahead_by 74, behind 0) |
| `git diff --stat v3.2.0 4ab636b` | 272 files changed, 194,181 insertions(+), 107,697 deletions(-) (most of it regenerated `site_data/` CSVs) |
| Releases (REST) | 5: v3.1.0 "3.1.0: audit depth", v3.2.0 "3.2.0: data accuracy" (both published 2026-11-17), data-20261113T180346Z (81658b6), data-20261119T115247Z (c0f7484), data-20261119T123559Z (4ab636b, published 2026-11-20T15:13Z) |
| Tags (REST and local) | same 5; **no v4.0.0 tag or release** although `pyproject.toml` version = 4.0.0 and CHANGELOG has `[4.0.0] — 2026-11-20` |
| Pages runs (latest 5) | all push/main/success: 4ab636b 2026-11-20T15:12Z (latest), c0f7484 11-19, d05bce2 11-19, 1d326c4 11-18, e80c5a3 11-18 |
| Runs on 4ab636b | CI push ✔, Pages ✔, Publish data ✔ (11-20); Data freshness alerts ✔ (11-23, 11-30); **Extract and build (schedule) ✔ 2026-12-04T06:47Z** (job `extract` success); Dependabot runs 11-27, 12-04 |
| Live site via Playwright | `page.goto` → `net::ERR_TUNNEL_CONNECTION_FAILED` → **Unverifiable from this session**; site content derived from Pages inputs below |

## Changes v3.2.0 → 4ab636b by area (A = added, M = modified; no deletions)

| Area | Files | Notes |
|---|---|---|
| src/ | 20 (5 A, 15 M), +1078/−84 | A: `src/pipeline/coverage.py`, `src/models/{claims,exec_walkthrough,metrics,program_screen}.py`; M: build, checks, export, extract, facts (FYTD log), marts, site (header clocks), savings, opportunities, backtest… `src/briefs`, `src/mcp` unchanged |
| sql/mart/ | 16 (1 A, 15 M), +62/−30 | A: `64_f_fte.sql`; M: 10_totals_by_fy, 15_agency_year, 21/28/30/31/34/35/37/38/39/43/44/47/48 (year windows → `history_first_fy`) |
| tests/ | 18 (10 A, 8 M), +743/−11 | A incl. `test_year_coverage.py`, `test_metrics.py`, `test_claims.py`, `test_program_screen*.py`, `test_site_embed.py`, `test_extract_workflow.py` |
| docs/ | 59 (12 A, 47 M), +2267/−809 | A: LAUNCH_CHECKLIST.md, repo-inventory.md, refresh-plan.md, gap-fixes.md, asset-map.{md,csv}, reconciliation/fy_audit.md + fy_alignment.csv, research/×2, 2 overview figures; M: data-governance.md (+450 lines), schemas/*, roadmap, models/payment_screen.md, figures |
| site_data/ | 132 (16 A, 116 M), +181,637/−96,690 | 152 → 168 files; snapshot run 20261113T180346Z → **20261119T123559Z**; adds `d_fytd_log.csv`, `f_fte`, `d_econ`, etc.; `totals_by_fy` gains FY2027 row `partial_year=True` |
| reference/ | 5 (4 A, 1 M) | A: `year_coverage.csv` (45 tables), `claim_sources.csv`, `gmi_public_page_claims.csv`, `audit_finding_programs.csv` |
| config/ | 3 (1 A, 2 M) | A: `metrics.yml`; M: `assumptions.yaml` (`years.history_first_fy: 2010`, `savings.tracking_fy: 2027`, payment-screen thresholds 1996/2017/2023), `dashboard.yaml` |
| .github/ | 4 M | workflows `pages.yml`, `extract-smoke.yml`, `freshness.yml`, ISSUE_TEMPLATE/config.yml |
| other | 13 | README, CHANGELOG, CITATION.cff, CONTRIBUTING, SUPPORT, Makefile, pyproject (3.2.0→4.0.0; google-genai 2.33.0→3.2.0), scripts/ (2 A: build_walkthrough.py, fy_audit.py), notebooks/ 2, legacy/ 2, mcp_server/ 1 |

### Specific features
- **FY2010 history:** `config/assumptions.yaml` `years.history_first_fy: &history 2010` (new in v4); `savings.first_fy`, `recommendations.vendor_detail.first_fy`, `payment_screen.first_fy` all `*history` (were 2022 at v3.2.0). Budget marts still start FY2017 (source limit). Payments source itself spans FY2008–FY2027 and `totals_by_fy` already started at FY2008 in v3.2.0.
- **FYTD:** FY2027 open year published with `partial_year` flag; `savings.tracking_fy: 2027` → `fytd_paid`; `d_fytd_log` (new; built in `src/pipeline/facts.py`) has **1 row**: FY2027, portal 2026-11-09T16:00:29Z, 132 days in, 36.16% elapsed, $18,069,430,213.49, 14,669 records, run 20261119T123559Z. Absent at v3.2.0.
- **Year-coverage guard:** `src/pipeline/coverage.py` + `reference/year_coverage.csv` (45 tables: payments/grants/budget/mixed/narrow), enforced in `checks.py` and `tests/test_year_coverage.py`. New in v4.
- **Header clocks:** v3.2.0 header already showed two *date-only* values ("Data as of YYYY-MM-DD, portal updated YYYY-MM-DD"). v4 relabels and adds time in Eastern: "Portal updated by DBM: <ts ET>, refreshed by GitHub: <ts ET>". Note: the portal clock is `max(portal_updated_utc)` across **all six sources**, not just payments as CHANGELOG says (coincides today: payments Nov 9 is the latest).
- **Docker/locks:** `Dockerfile`, `compose.yaml`, `.dockerignore` added 2026-11-15 (8438886); `uv.lock`, `requirements.lock.txt` added 2026-11-15 (b1c5da6; lock last touched c41f4c0 same day). **All pre-existing at v3.2.0; none changed in v4.** `pyproject.toml` changed (google-genai pin 2.33.0→3.2.0) without a matching `uv.lock`/`requirements.lock.txt` update → possible lock drift for the `ai` extra.
- **Tests:** `def test_` count (git grep over tests/): **296 at v3.2.0 (50 files) → 361 at 4ab636b (60 files)**, +65.
- **CHANGELOG inconsistency:** 4.0.0 entry says "The payment screen stays FY2022–FY2026" in one bullet and "Payment screen from FY2010 … covers FY2010–FY2026" in another; config (`payment_screen.first_fy: *history`) and `year_coverage.csv` confirm FY2010–FY2026 — the first bullet is stale.

## Figures currency (docs/figures/**, 37 files)

- **32 of 37 changed** between v3.2.0 and 4ab636b: all of `docs/figures/readme/*` except `explorer.png` (last 2026-11-20, 83612bf); `pipeline.{mmd,png}` (11-20); all `overview/*` (2 new), `budget_by_stage`, `reconciliation`, `rows_by_year`, `vendor_concentration(_hhi)` (11-19, 59842c2).
- **Unchanged (pre-v4):** `readme/explorer.png` (2026-11-17, 198db3e — **referenced in README, predates v4 UI**), `dashboard_overview.png` (11-09), `check_history.png` (11-10), `data_hierarchy.png` (11-10), `data_hierarchy.mmd` (11-06).
- README image refs (16 PNGs under docs/figures/readme + reconciliation.png, rows_by_year.png): all regenerated for v4 except `explorer.png`. README badges: version 4.0.0, data as of 2026-11-19, 145/145 checks.
- No figure is newer than 2026-11-20; none reflects the 2026-12-04 extract (which did not change committed data anyway).

## What the live site shows (derived, not observed)

`pages.yml` builds on push to main from the **checked-in `site_data/`** (`make site`), not from a fresh extract. Latest Pages run = 4ab636b, 2026-11-20T15:12Z, success, and no push to main since. So the live site should be the v4.0.0 build with snapshot run 20261119T123559Z; header ≈ "Portal updated by DBM: Nov 9, 2026, 11:00 AM EST, refreshed by GitHub: Nov 19, 2026, 7:35 AM EST … Built from commit 4ab636b". The v3 live site (header "Data as of 2026-11-13, portal updated 2026-11-09") is no longer live.

## SIDE-BY-SIDE

| Dimension | v3 baseline (v3.2.0 tag 9219c51 / live site before 11-20) | release/v4.0.0 (ffa42f9) & main (4ab636b) | What changed & alignment check (verified) |
|---|---|---|---|
| Branch & release state | v3.2.0 = 9219c51 (2026-11-17), 136 commits (API). Was what Pages served until v4 merged. | release/v4.0.0 = ffa42f9 (209 commits, API); main = 4ab636b (210, API). Trees identical (b253579). | "209 commits" ⚠️ partly — true for release/v4.0.0 (API), main has 210; shallow local clone shows 172/173, so a local count would be wrong. "1 commit behind main" ✅ verified (0/1; the 1 commit is the PR #34 merge commit, zero content difference). 74 commits v3.2.0→main. |
| Versioning & tags | Tags/releases v3.1.0 (3d70a2f), v3.2.0 (9219c51); pyproject 3.2.0. | pyproject 4.0.0; CHANGELOG `[4.0.0] — 2026-11-20`; README badge 4.0.0; **no v4.0.0 tag/release**. data-20261119T123559Z tag sits on 4ab636b. | "5 releases/tags" ⚠️ partly — 5 releases and 5 tags ✅, but only 2 are version releases; 3 are `data-*` exports; v4.0.0 is untagged/unreleased ❌ gap. |
| Fiscal-year & time-series scope | Savings/vendor drill/payment screen from FY2022; open year held back from vendor/area/agency views; `totals_by_fy` FY2008–FY2026. | `years.history_first_fy: 2010`; payments/grants marts FY2010→open year; budget FY2017→; FY2027 published `partial_year`, tagged FYTD; payment screen FY2010–FY2026 with 3 dated thresholds; `d_fytd_log` 1 row. | FY2010 history ✅; FYTD ✅ (FY2027 $18.07B, 14,669 records, 36.2% of year elapsed at Nov 9 portal refresh). CHANGELOG self-contradiction on payment-screen window ⚠️ (config says FY2010). |
| Header clocks & coverage guards | Two date-only stamps ("Data as of 2026-11-13, portal updated 2026-11-09"); no coverage guard. | "Portal updated by DBM" + "refreshed by GitHub", timestamps in ET; `coverage.py` + `year_coverage.csv` (45 tables) enforced in build checks and CI test. | Two clocks ✅ (but ⚠️ "new" overstated — v3 already had two dates; v4 adds times/labels; portal clock = max over all sources, not payments only). Guard ✅ new in v4. |
| Data currency / automation | Snapshot run 20261113T180346Z; data tag data-20261113T180346Z. | Snapshot run 20261119T123559Z (145/145 checks, portal payments 2026-11-09); latest data tag data-20261119T123559Z; scheduled Extract and build ✅ 2026-12-04 on 4ab636b. | Dec 4 run ✅ succeeded, but `extract-smoke.yml` has `contents: read` and only builds/keeps evidence — it **does not commit `site_data/`, push, redeploy Pages or create a data-* release** (those trigger only on push to main). So live data is still the Nov 19 run / Nov 9 portal stamp ❌ if any claim says the site was refreshed Dec 4. Cron is `23 7 3 * *` (3rd); run started Dec 4 06:47Z. |
| Figures & screenshots currency | Figures as of ≤2026-11-17. | 32/37 figures regenerated 11-19/11-20; `readme/explorer.png` (11-17) and 4 older diagrams unchanged. | ⚠️ mostly current to v4.0.0; `explorer.png` (README-referenced) predates v4; no figure reflects anything after 11-20. |
| Governance, AI & docs | GOVERNANCE.md, SECURITY.md, .github/CODEOWNERS, docs/mcp.md, docs/data-governance.md present. | Same governance files unchanged; data-governance.md +450 lines (new marts incl. d_fytd_log); new LAUNCH_CHECKLIST, repo-inventory, refresh-plan, gap-fixes, asset-map, fy_audit; `config/metrics.yml` registry; AI layer: src/briefs & src/mcp unchanged, google-genai pin 2.33.0→3.2.0. | ✅ docs expanded; governance/AI code essentially unchanged in v4 (only the pin bump). |
| Reproducibility (Docker / locks) | Dockerfile, compose.yaml, .dockerignore (8438886, 11-15); uv.lock, requirements.lock.txt (b1c5da6/c41f4c0, 11-15) — **already present**. | Unchanged. | ❌ any claim these are new in v4 is wrong — pre-existing at v3.2.0. ⚠️ pyproject pin bumped without lockfile update. |
| Tests & checks | 296 `def test_` in 50 files; 143 data checks (Nov 13 run). | 361 tests in 60 files (+65); 145 data checks pass; CI ✔ on push 4ab636b and on PR #32. | ✅ verified counts by `git grep`; tests not re-run in this session. |

## Key corrections to the external claims
1. "209 commits" — right only for release/v4.0.0; main = 210. Counts from this shallow clone (172/173) are wrong; use the API.
2. "1 commit behind main" — correct, but that commit is the release merge commit with no content difference (identical trees).
3. "5 releases/tags" — the count is right, but 3 are data exports and there is **no v4.0.0 tag or GitHub release** even though everything else says 4.0.0.
4. Docker/compose/uv.lock/requirements.lock.txt are **not** v4 additions (added 2026-11-15, before v3.2.0).
5. The Dec 4 scheduled extract succeeded but changed nothing published: no new data-* release, no Pages deploy; the site still carries Nov 19 run / Nov 9 portal data.
6. Header "two clocks" is a refinement (timestamps + labels), not a new idea; the portal clock uses the latest of all six sources.
7. CHANGELOG 4.0.0 contradicts itself on the payment-screen window (FY2022–26 vs FY2010–26); config says FY2010–26.
8. Live site not directly verifiable from this session (proxy blocks *.github.io).
