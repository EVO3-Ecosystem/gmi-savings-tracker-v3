# Cloudflare Workers: inventory, repair and overhaul plan (Dec 9, 2026)

Part of the [repo-health audit](AUDIT-2026-12-09.md). It covers the `goaiarchitect.com` zone and the Workers in the same account. The inventory below was read through the Cloudflare API on Dec 9, 2026.

## Changes made on Dec 9 (owner-approved)

| Change | Before | After |
|---|---|---|
| New DNS record | (none) | `gmi.goaiarchitect.com` CNAME to `evo3-ecosystem.github.io`, **DNS-only**, so GitHub Pages can issue its TLS certificate |
| Worker route repaired (id `6380e551…`) | `goaiarchitect.com/](https://.goaiarchitect.com/`: a pasted Markdown link, no Worker attached | `goaiarchitect.com/*`, still with no Worker attached. Valid syntax, and still has no effect, because the apex is DNS-only and routes only run on proxied hostnames |

**Still to do by the owner:**
1. In GitHub, go to Settings, then Pages, then Custom domain, and enter `gmi.goaiarchitect.com`. Once the certificate is issued, turn on "Enforce HTTPS".
2. Decide whether the repaired route should run a Worker; see decision D1 below.

## Current inventory (account "S.napier430@gmail.com's Account")

| Resource | What it is | Last changed | Notes |
|---|---|---|---|
| Zone `goaiarchitect.com` (Free plan) | Apex A records point to GitHub Pages, DNS-only; `www` is a proxied CNAME to `snapaiarchitect.github.io`; email via Email Routing; a TXT record `hosting-site=…` | — | `www` is proxied while the apex is not, so the two behave differently |
| Zone `evo-3.com` | Custom domain served by the `evo3` Worker | — | — |
| Worker `evo3` | Bindings: Assets, D1 `DB`, KV `RL`, Queue `LEAD_QUEUE`, Send Email, Anthropic key (secret). Cron `*/15`. Observability on | 2026-12-09 | The active production app (leads and chat). Serves `evo-3.com` and `www.evo-3.com` |
| Worker `evo3-ops` | D1 and KV, 4 crons, ops tokens | 2026-11-23 | Ops companion to `evo3`; compatibility date 2025-11-01 is old |
| Worker `goevo3` | Route `goevo3.com` (zone not in this account) | 2026-06-21 | Probably dead. Candidate to retire |
| Worker `the-ai-architect` | No bindings, no route, workers.dev off | 2026-09-14 | Unreachable. Either bind it to the apex (D1) or retire it |
| Worker `zeus-ops-platform` | Its only binding is a **D1 database named `OPENROUTER_API_KEY`** | 2026-09-14 | Unreachable. A D1 database is the wrong place for an API key: move the key to a secret, or retire the Worker |
| Pages `ai-architect-website` (repo `the-ai-architect`) | `ai-architect-website.pages.dev`, no custom domain | 2026-12-03 | Duplicates the `the-ai-architect` Worker and the GitHub Pages site on the apex. Three ways of serving one site |
| D1 databases | `evo3-db`, `evo3-ops-db`, `app-database` | — | `app-database` has no Worker using it |

## Decisions for the owner

- **D1. What should serve the portfolio apex?** Choose one host. Today GitHub Pages serves it, while a Pages project and a Worker of the same name sit unused.
  - Keep GitHub Pages: delete the Pages project and the Worker.
  - Or move to Workers Static Assets: bind `the-ai-architect` to the apex as a Custom Domain and drop the route.
- **D2. `www`:** add a 301 redirect rule from `www` to the apex, so there is one canonical host.
- **D3. Retire unused Workers:** `goevo3` and `zeus-ops-platform` (after moving or rotating that key), plus the unused `app-database`.

---

## Research: best practices, route repair, product catalog, target architecture

Scope: goaiarchitect.com (Cloudflare Free zone). Apex is served by GitHub Pages with DNS-only records. `www` is a proxied CNAME to a GitHub user site. Workers in the account: `evo3`, `evo3-ops`, `goevo3`, `the-ai-architect`, `zeus-ops-platform`. Pages project: `ai-architect-website`. New hostname: `gmi.goaiarchitect.com` pointing at GitHub Pages.
Method: live web search on 2026-12-09, research only. No repository or Cloudflare changes were made. WebFetch could not reach developers.cloudflare.com from this session (the host is not on the session's network allowlist), so every claim below rests on search-result excerpts from Cloudflare docs. Where sources conflicted, this report says so. Check exact numbers on the live pages before relying on them.

---

## 1. Workers best practices (cited)

| # | Practice | What to do for this account | Source |
|---|---|---|---|
| 1 | **Follow the official Best Practices guide** (published Feb 2026) | Use it as the review checklist for all 5 Workers | [Workers best practices][bp], [changelog][bp-cl] |
| 2 | **Keep config as code in `wrangler.jsonc`** | Cloudflare recommends `wrangler.jsonc` for new projects, and some newer Wrangler features only work with JSON config. Commit one `wrangler.jsonc` per Worker and treat it as the source of truth, not the dashboard. | [Wrangler configuration][wcfg] |
| 3 | **Compatibility date and flags** | Set `compatibility_date` to today on new Workers and bump it periodically on existing ones to pick up new APIs and fixes. Add `"compatibility_flags": ["nodejs_compat"]` when you need Node APIs. | [Workers best practices][bp] |
| 4 | **Turn on observability before production** | Add `"observability": { "enabled": true, "head_sampling_rate": 1 }`; the default sampling rate is 1, i.e. 100%. Free plan: 200,000 log events/day. Retention is 7 days on one docs page and 3 days in a datasets table, so check. Also enable source maps (`"upload_source_maps": true`) so stack traces map back to your source. One docs page says that from 2026-12-01, stored traces count toward account ingestion and storage, so check this. | [Workers Logs][logs], [Traces][traces], [best practices][bp] |
| 5 | **Keep secrets out of config and git** | Use `wrangler secret put KEY`. Local values go in `.dev.vars` or `.env`, which must be gitignored. Declare required secret names under `secrets` in config so a deploy fails if one is missing. With gradual deployments, use `wrangler versions secret put` instead, because `secret put` deploys immediately. Secrets Store is the account-level option. | [Secrets][secrets], [Secrets Store + Workers][ss] |
| 6 | **Prefer Workers Static Assets over Pages for new work** | Cloudflare now says to start new projects on Workers, which serve static assets and SSR together. Static asset requests are free and unlimited. Pages Functions are billed at Workers rates. Migration differences: on Workers, assets are served before the Worker script unless you set `assets.run_worker_first`; the `ASSETS` binding must be declared by hand; use `.assetsignore` to exclude files. Free plan limits: 20,000 assets per version, 25 MiB per file. Caveat: once the free request limit is exceeded, asset requests that invoke the Worker get a 429. | [Migrate from Pages][mig], [Full-stack on Workers blog][fsblog], [Static assets billing/limits][salim], [asset limits changelog][salcl], [GitHub Pages → Workers guide][ghp2w] |
| 7 | **Use Custom Domains when the Worker is the origin; use Routes when an origin sits behind it** | Custom Domains create the DNS record and certificate for you, can be called with `fetch()` from the same zone, and do not support wildcards. Routes map URL patterns onto proxied hostnames that already have an origin. A route `/*` on a `100::` CNAME should become a Custom Domain. | [Routing overview][routing], [Custom Domains][cd] |
| 8 | **Route pattern syntax** | The only operator is `*` (zero or more characters); patterns are not regex. Valid forms: `example.com/*`, `*.example.com/*`, `www.example.com/images/*`. Matching runs on the full URL, including the query string. The more specific pattern wins (`www.example.com/*` beats `*.example.com/*`). Hosts in routes created on or after 2023-10-15 are case-insensitive. Hosts must have a **proxied** DNS record. | [Routes][routes], [route matching][rmatch] |
| 9 | **Smart Placement only where a Worker calls a distant backend** | `"placement": { "mode": "smart" }` (all plans). It needs steady traffic from several locations, and analysis can take up to 15 minutes. It only affects `fetch` handlers. Check the `cf-placement` response header. Explicit Placement Hints (`placement.host`/`hostname`) arrived in Jan 2026. Use it for a Worker that calls Socrata, Hugging Face or a database; skip it for pure-cache Workers. | [Placement][place], [Placement hints changelog][phint] |
| 10 | **Rate-limit public endpoints** | The Rate Limiting binding is GA (Sept 2025). Configure `ratelimits` with `limit` and a `period` of 10 or 60 s. Counters are per Cloudflare location, not global, so treat it as a coarse filter. Requires Wrangler 4.36.0 or later. | [Rate limit binding][rl], [GA changelog][rlga] |
| 11 | **Deploy from CI, not a laptop** | Option A is **Workers Builds** (Git integration for GitHub/GitLab; runs `npx wrangler deploy` on push and shows build status in GitHub). Option B is **GitHub Actions** with `cloudflare/wrangler-action`, a scoped API token stored as a repo secret, and `accountId`. The docs show `@v3` and the action's index shows `@v4`, so pin the current major. | [Workers Builds][builds], [Git integration][gitint], [GitHub Actions][gha], [wrangler-action][wa], [Builds limits][bldlim] |
| 12 | **Versions and gradual deployments** | `wrangler versions upload` then `wrangler versions deploy`, splitting traffic between two versions, e.g. 10/90. Only the last 100 uploaded versions can be used. Version affinity keeps each user on one version. Watch error rates and roll back if they rise. Durable Objects need special handling. | [Gradual deployments][gd], [Versions & deployments][vd], [Version affinity][va] |
| 13 | **Know the free-plan ceilings** | 100,000 requests/day (reset at 00:00 UTC). 10 ms CPU per invocation; time spent waiting on fetch, KV or databases is not counted. 50 subrequests per request. Going over the CPU limit returns error 1102. | [Workers pricing][wpr], [Workers limits][wlim] |

Minimal `wrangler.jsonc` baseline (template, not checked against the official JSON schema):
```jsonc
{
  "$schema": "node_modules/wrangler/config-schema.json",
  "name": "gaa-api",
  "main": "src/index.ts",
  "compatibility_date": "2026-12-09",
  "compatibility_flags": ["nodejs_compat"],
  "workers_dev": false,
  "preview_urls": false,
  "upload_source_maps": true,
  "observability": { "enabled": true, "head_sampling_rate": 1 },
  "routes": [{ "pattern": "api.goaiarchitect.com", "custom_domain": true }],
  "secrets": { "required": ["ALERT_WEBHOOK"] }   // check the key name against the secrets docs
}
```

---

## 2. Repairing the route `goaiarchitect.com/](https://.goaiarchitect.com/` (no script)

**What it is.** Someone pasted a Markdown link (`[text](https://…)`) into the route field. The dashboard stored the text literally. Read as a route pattern, it means:
- host = `goaiarchitect.com`
- path = `/](https://.goaiarchitect.com/`, a literal string with **no trailing `*`**.

Patterns use only the `*` wildcard and are matched against the full URL ([Routes][routes]). So this pattern matches only a request to exactly `https://goaiarchitect.com/](https://.goaiarchitect.com/`. In practice it matches nothing and serves no purpose. The `.goaiarchitect.com` fragment, an empty label before a dot, also suggests `*.goaiarchitect.com` lost its `*` along the way.

**What a route with no script does.** A route whose Worker is *None* tells Cloudflare **not** to run any Worker for matching requests. Cloudflare's own docs use this to carve exclusions out of broader wildcard routes, for example "add a second route for your zone's own hostnames with Worker set to None" ([Worker as origin, Cloudflare for SaaS][wao]). Because the more specific pattern wins ([Routes][routes]), a None route switches Workers off for whatever it covers.

**Does it affect anything today?** Almost certainly not:
1. The path is literal and will never match real traffic.
2. The apex is **DNS-only (grey cloud)**. Routes only run on hostnames with a proxied DNS record ([Routes][routes]), so no route on the apex fires, whatever its pattern.

**Likely intent and recommended fix.**
| Intended pattern | Meaning | Recommendation |
|---|---|---|
| `goaiarchitect.com/*` with a script | Run a Worker on the whole apex | Has no effect while the apex is DNS-only on GitHub Pages. If you want a Worker in front of the apex, proxy it, or move the site to Workers Static Assets with a Custom Domain. |
| `*.goaiarchitect.com/*` with a script | Run a Worker on every proxied subdomain | **Avoid.** It would also catch `www`, which is proxied, and any future proxied hosts. Use per-host Custom Domains instead. |
| `*.goaiarchitect.com/*` with **None** | Make sure no Worker ever runs on subdomains | Only useful as an explicit guard. Cleaner to have no wildcard route at all. |

**Action, Phase 0:** **Delete the route.** Do not edit it. Add routes back only from `wrangler.jsonc` in git, so that pasted text can never become config again. After the change, list the zone's routes through the API or dashboard and confirm none contain `](` or `https://`.

**Note for `gmi.goaiarchitect.com` → GitHub Pages.** Keep the CNAME to `<user>.github.io` **DNS-only**. GitHub Pages issues its own certificate, and the usual advice is to leave the record unproxied, at least until that certificate is issued (general practice, not covered by the Cloudflare sources here). While it is DNS-only, no Worker route can touch `gmi.`, which is the desired state.

---

## 3. Product catalog, prioritized for a freelance data scientist / AI architect

Effort: S is under a day, M is 1 to 3 days, L is a week or more. Value is High, Med or Low for portfolio, lead-generation and client-demo impact. Free-tier figures come from the cited pricing and limits pages as of 2026-12-09.

| Pri | Use case (for this person) | Products | Free-tier limits (cited) | Effort | Value |
|---|---|---|---|---|---|
| **1** | **Public data API** `api.goaiarchitect.com/v1/md-finance/...`. Serves the tracker's `site_data` JSON/CSV from R2 with `Cache-Control`/ETag, CORS, and a versioned path per monthly release. The monthly GitHub Action uploads to R2 after the DuckDB build. | Workers, R2, Cache API, Rate Limiting binding | Workers: 100k req/day, 10 ms CPU ([pricing][wpr]). R2: 10 GB-month storage, 1M Class A and 10M Class B ops/month, **no egress fees** ([R2 pricing][r2]). Rate limit binding: no extra charge ([rl]) | S–M | High. A citable, stable API turns a static site into a product. |
| **2** | **Socrata freshness checker.** A cron job (e.g. daily) calls the SODA metadata endpoint for each source dataset, stores `rowsUpdatedAt`, row counts and HTTP status in D1, and alerts by email or webhook when a dataset changes or goes stale. It can also trigger the GitHub Action through `repository_dispatch`. | Cron Triggers, D1, Email (send binding) | Cron cap is 5 per account on Free per the limits page; other sources say 3 per Worker, so check ([cron][cron], [limits][wlim]). D1: 5M rows read and 100k rows written/day, 5 GB total, 500 MB per DB; since 2026-09-01, queries **fail** once a daily limit is exceeded ([D1 pricing][d1], [enforcement][d1enf]). Email to verified addresses is free ([send bindings][sendb]) | S–M | High. Shows data-ops maturity and catches upstream breakage before users do. |
| **3** | **Contact / lead form** on the portfolio. Turnstile widget, server-side siteverify in a Worker, write the lead to D1, email a notification to the owner. | Turnstile, Workers, D1, Email Service send binding | Turnstile free, up to 20 widgets ([Turnstile plans][ts]). Email to verified destinations free and not counted against quota ([send bindings][sendb]) | S | High. Direct lead generation, no third-party form SaaS. |
| **4** | **Remote MCP server** `mcp.goaiarchitect.com` that exposes the tracker (search agencies or vendors, time series, dataset metadata) as MCP tools for Claude and other clients. Reads from R2/D1. Authless for public data, OAuth if extended. | Workers, Agents SDK (`createMcpHandler`; `McpAgent` is marked legacy), optional workers-oauth-provider | Workers free limits apply. Durable Objects (only needed for stateful `McpAgent`) are on Free: SQLite-backed only, 5 GB total ([DO limits][dol]) | M | High. Strong "AI architect" signal: Claude can query the user's own public data. |
| **5** | **AI Q&A over the tracker docs and methodology**, with "Ask the tracker" on `gmi.` or the portfolio. Option (a) **AI Search** (managed RAG) indexes an R2 bucket of docs. Option (b) build it yourself with Vectorize, Workers AI embeddings and an LLM. Put **AI Gateway** in front of every model call for caching, rate limits and logs. | AI Search (formerly AutoRAG), Vectorize, Workers AI, AI Gateway | AI Search: billed since 2026-11-01; free tier of 1,000 semantic + 1,000 full-text queries/month; embedding/reranking free with select Workers AI models ([AI Search limits][ais], [GA blog][aisga]). Vectorize: 30M queried dims/month free ([Vectorize pricing][vz]). Workers AI: 10,000 Neurons/day ([WAI pricing][wai]). AI Gateway: core features (analytics, caching, rate limiting) free; 100k logs total on Free; gateways created after 2026-09-24 follow Workers Logs pricing ([AIG pricing][aig]) | M | High. Live demo of a RAG pattern; keep it cheap with the AI Gateway cache. |
| **6** | **Portfolio and product analytics** | Web Analytics (cookie-less JS beacon, works without proxying, so it also works on DNS-only GitHub Pages hosts). Workers Analytics Engine for API and MCP usage metrics. | Web Analytics free ([Web Analytics][wa-an], [about][wa-about]). Analytics Engine: 100k data points written and 10k read queries/day on Free ([AE pricing][ae]) | S | Med–High. Evidence of usage for case studies. |
| **7** | **Client-demo sandboxes** `demo-<client>.goaiarchitect.com` behind Cloudflare Access (email OTP or Google login), each a Worker or Static Assets app | Zero Trust Access, Workers Static Assets, Custom Domains | Zero Trust Free: up to 50 users, $0 ([Access][access], [ZT plans][ztplans]) | S–M | High. Private demos without hosting accounts per client. |
| **8** | **OG-image / chart-snapshot generation.** Render shareable PNG cards for tracker pages or charts. Better: pre-render in CI and cache in R2. | Browser Rendering (now also called Browser Run), R2 | Free: 10 min browser time/day, 3 concurrent browsers; 429 after the cap ([BR limits][brl], [BR pricing changelog][brp]) | M | Med. Polish for social sharing. Pre-render in CI to stay inside the free minutes. |
| **9** | **Redirect / short-link Worker** `go.goaiarchitect.com/<slug>`, mapping slugs to case studies, HF dataset, LinkedIn. Mappings in KV, click counts in Analytics Engine. | Workers, KV, Analytics Engine | KV Free: 100k reads/day, 1,000 writes/day, 1 GB ([KV limits][kv], [KV pricing][kvp]) | S | Med. Trackable links in proposals and talks. |
| **10** | **Durable pipelines**: a multi-step refresh with retries (check Socrata, then trigger GitHub Action, then wait, then validate exports, then publish to R2/HF, then notify) | Workflows, Queues | Workflows on Free, billed as Workers CPU and requests; state kept 3 days on Free ([Workflows pricing][wfp], [limits][wfl]). Queues on Free since Feb 2026: 10k ops/day, 24 h retention ([Queues free][qfree], [Queues pricing][qp]) | M–L | Med. Worth it once there are more than 2 or 3 data products. |
| **11** | **Live SQL from a client's Postgres** for consulting demos | Hyperdrive | Free plan included, 100k queries/day ([Workers pricing][wpr]) | M | Low–Med. Only for client work that runs on Postgres. |
| **12** | **Per-session state** (chat history for the Q&A bot, MCP sessions) | Durable Objects (SQLite) | Free: SQLite-backed only, 5 GB total, 1 GB per object, 100 classes ([DO limits][dol], [DO pricing][dop]) | M | Med. Pulled in by #4 and #5 if they need state. |
| **13** | **Inbound email** `hello@goaiarchitect.com` → Gmail, optionally parsed by an Email Worker | Email Routing / Email Workers | See [Email Routing limits][erl] | S | Med. Professional address at no cost. |

**Free-tier warning (Workers Paid, $5/month).** #4, #5 and #8 can run into daily caps: 10 ms CPU, 10k Neurons, 10 browser-minutes. Several products (D1, KV, Workers AI) **fail** at the cap instead of billing. A $5/month Workers Paid plan ([D1 pricing][d1] lists it with 25B rows read/month) removes most of these cliffs. Upgrade once traffic or a client demo depends on the services.

---

## 4. Recommended target architecture for goaiarchitect.com

### Subdomain map
| Hostname | Serves | DNS/proxy | Cloudflare compute |
|---|---|---|---|
| `goaiarchitect.com` (apex) | Portfolio on GitHub Pages | DNS-only (as today) | None. Optionally, later in Phase 3, move to Workers Static Assets and proxy it. |
| `www.goaiarchitect.com` | Portfolio (GitHub user site) | Proxied CNAME | Use a Redirect Rule (or a tiny Worker) to send `www` → apex with a 301, so there is one canonical host. |
| `gmi.goaiarchitect.com` | Maryland public-finance tracker (GitHub Pages) | **DNS-only** CNAME to `<user>.github.io` | None. Add the Web Analytics beacon in the HTML. |
| `api.goaiarchitect.com` | Data API (R2-backed JSON/CSV, CORS, caching, rate limits) | Custom Domain (auto DNS) | Worker `gaa-api` + R2 + Rate Limiting + Analytics Engine |
| `mcp.goaiarchitect.com` | Remote MCP server over tracker data | Custom Domain | Worker `gaa-mcp` (Agents SDK), reads R2/D1 |
| `ask.goaiarchitect.com` (or `/ask` on api) | RAG Q&A | Custom Domain | AI Search or Vectorize + Workers AI behind AI Gateway |
| `ops.goaiarchitect.com` | Ops dashboard and freshness status | Custom Domain **behind Access** | Worker `gaa-ops` (cron + D1 + email) |
| `go.goaiarchitect.com` | Short links | Custom Domain | Worker `gaa-links` + KV |
| `demo-*.goaiarchitect.com` | Client sandboxes | Custom Domain per demo (Custom Domains do not support wildcards) | Static Assets Workers, **Access**-protected |
| MX/TXT | `hello@` → inbox | Email Routing | Optional Email Worker |

### Phased rollout
**Phase 0: hygiene (1 to 2 days)**
1. **Delete the malformed script-less route** (section 2). Confirm no other route contains `](` or `https://`.
2. **Inventory and consolidate the overlapping Workers** `evo3`, `evo3-ops`, `goevo3`, `the-ai-architect`, `zeus-ops-platform`, and the Pages project `ai-architect-website`. For each, record its last deploy, routes/custom domains, bindings and request volume (from Workers metrics). Retire anything with no traffic and no binding consumers. The `evo3` and `goevo3` pair and the `the-ai-architect` and `ai-architect-website` pair look like duplicates. Disable `workers_dev` and preview URLs on anything you keep that should not be public.
3. **Put each surviving Worker in git** with a `wrangler.jsonc` (current `compatibility_date`, `nodejs_compat` if needed, `observability.enabled`, `upload_source_maps`) and deploy only through Workers Builds or `wrangler-action`.
4. Move all secrets to `wrangler secret` or Secrets Store, declare required secrets, and gitignore `.dev.vars`.
5. Turn on Web Analytics for the apex and `gmi.`. Set `gmi.` up as DNS-only and wait until the GitHub Pages certificate is issued.

**Phase 1: data products as APIs (1 to 2 weeks)**
- `api.` Worker + R2. The monthly GitHub Action uploads `site_data/*` to `r2://md-finance/<YYYY-MM>/` and `latest/`. Cache headers, CORS `*` for GET, Rate Limiting binding, Analytics Engine usage metrics.
- `ops.` Socrata freshness cron → D1 → email alert, with optional `repository_dispatch`. Put it behind Access.
- Contact form with Turnstile → D1 → email.

**Phase 2: AI surface (2 to 3 weeks)**
- `mcp.` remote MCP server (start authless and read-only) exposing tracker tools. Document it on the portfolio as a case study.
- Q&A over methodology docs: AI Search on an R2 docs bucket, with all model calls through AI Gateway (cache plus rate limit).
- Gradual deployments for `api.` and `mcp.`, e.g. 10% → 100%.

**Phase 3: scale and polish (as needed)**
- Workflows (and Queues if needed) for the end-to-end refresh pipeline across several datasets.
- Browser Rendering for OG cards, or pre-render in CI.
- Access-protected `demo-*` sandboxes for clients, and `go.` short links.
- Optionally migrate the portfolio from GitHub Pages / Pages project to **Workers Static Assets** on the apex, following Cloudflare's Pages→Workers and GitHub Pages→Workers guides, to unify hosting, logs and deploys.
- Consider Workers Paid ($5/month) once any Phase 2 service carries real traffic.

---

## 5. References (accessed 2026-12-09)

[bp]: https://developers.cloudflare.com/workers/best-practices/workers-best-practices/
[bp-cl]: https://developers.cloudflare.com/changelog/post/2026-02-15-workers-best-practices/
[wcfg]: https://developers.cloudflare.com/workers/wrangler/configuration
[logs]: https://developers.cloudflare.com/workers/observability/logs/workers-logs/
[traces]: https://developers.cloudflare.com/workers/observability/traces
[secrets]: https://developers.cloudflare.com/workers/configuration/secrets
[ss]: https://developers.cloudflare.com/secrets-store/integrations/workers
[mig]: https://developers.cloudflare.com/workers/static-assets/migrate-from-pages/
[fsblog]: https://blog.cloudflare.com/full-stack-development-on-cloudflare-workers/
[salim]: https://developers.cloudflare.com/workers/static-assets/billing-and-limitations
[salcl]: https://developers.cloudflare.com/changelog/2025-09-02-increased-static-asset-limits/
[ghp2w]: https://developers.cloudflare.com/workers/static-assets/migration-guides/github-pages-to-workers/
[routing]: https://developers.cloudflare.com/workers/configuration/routing
[cd]: https://developers.cloudflare.com/workers/configuration/routing/custom-domains/
[routes]: https://developers.cloudflare.com/workers/configuration/routing/routes/index.md
[rmatch]: https://developers.cloudflare.com/workers/api/route-matching/
[wao]: https://developers.cloudflare.com/cloudflare-for-platforms/cloudflare-for-saas/start/advanced-settings/worker-as-origin
[place]: https://developers.cloudflare.com/workers/configuration/placement/
[phint]: https://developers.cloudflare.com/changelog/2026-01-22-explicit-placement-hints/
[rl]: https://developers.cloudflare.com/workers/runtime-apis/bindings/rate-limit/
[rlga]: https://developers.cloudflare.com/changelog/2025-09-19-ratelimit-workers-ga/
[builds]: https://developers.cloudflare.com/workers/ci-cd/builds
[gitint]: https://developers.cloudflare.com/workers/ci-cd/builds/git-integration/
[gha]: https://developers.cloudflare.com/workers/ci-cd/external-cicd/github-actions/
[wa]: https://www.github.com/cloudflare/wrangler-action
[bldlim]: https://developers.cloudflare.com/workers/ci-cd/builds/limits-and-pricing/
[gd]: https://developers.cloudflare.com/workers/versions-and-deployments/gradual-deployments/
[vd]: https://developers.cloudflare.com/workers/versions-and-deployments/
[va]: https://developers.cloudflare.com/workers/versions-and-deployments/gradual-deployments/version-affinity/index.md
[wpr]: https://developers.cloudflare.com/workers/platform/pricing/
[wlim]: https://developers.cloudflare.com/workers/platform/limits
[cron]: https://developers.cloudflare.com/workers/configuration/cron-triggers/
[d1]: https://developers.cloudflare.com/d1/platform/pricing/
[d1enf]: https://developers.cloudflare.com/changelog/post/2026-09-01-d1-free-tier-limit-enforcement/
[r2]: https://developers.cloudflare.com/r2/pricing
[kv]: https://developers.cloudflare.com/kv/platform/limits
[kvp]: https://developers.cloudflare.com/kv/platform/pricing
[wai]: https://developers.cloudflare.com/workers-ai/platform/pricing/
[vz]: https://developers.cloudflare.com/vectorize/platform/pricing/
[ais]: https://developers.cloudflare.com/ai-search/platform/limits-pricing
[aisga]: https://blog.cloudflare.com/ai-search-ga/
[aig]: https://developers.cloudflare.com/ai-gateway/reference/pricing
[mcp]: https://developers.cloudflare.com/agents/model-context-protocol/guides/remote-mcp-server/
[mcpbuild]: https://developers.cloudflare.com/agents/guides/build-mcp-server
[mcpblog]: https://blog.cloudflare.com/remote-model-context-protocol-servers-mcp/
[brl]: https://developers.cloudflare.com/browser-rendering/limits/
[brp]: https://developers.cloudflare.com/changelog/2025-07-28-br-pricing/
[dol]: https://developers.cloudflare.com/durable-objects/platform/limits
[dop]: https://developers.cloudflare.com/durable-objects/platform/pricing
[qfree]: https://developers.cloudflare.com/changelog/2026-02-04-queues-free-plan/
[qp]: https://developers.cloudflare.com/queues/pricing/
[wfp]: https://developers.cloudflare.com/workflows/reference/pricing
[wfl]: https://developers.cloudflare.com/workflows/reference/limits
[ae]: https://developers.cloudflare.com/analytics/analytics-engine/pricing
[ts]: https://developers.cloudflare.com/turnstile/plans
[sendb]: https://developers.cloudflare.com/email-service/configuration/send-bindings/
[erl]: https://developers.cloudflare.com/email-routing/limits/
[access]: https://www.cloudflare.com/teams-access/
[ztplans]: https://www.cloudflare.com/plans/sase-zero-trust.md
[wa-an]: https://cloudflare.com/web-analytics
[wa-about]: https://developers.cloudflare.com/web-analytics/about/

- Workers best practices: https://developers.cloudflare.com/workers/best-practices/workers-best-practices/
- Best practices changelog (2026-02-15): https://developers.cloudflare.com/changelog/post/2026-02-15-workers-best-practices/
- Wrangler configuration: https://developers.cloudflare.com/workers/wrangler/configuration
- Workers Logs: https://developers.cloudflare.com/workers/observability/logs/workers-logs/
- Traces: https://developers.cloudflare.com/workers/observability/traces
- Secrets: https://developers.cloudflare.com/workers/configuration/secrets
- Secrets Store + Workers: https://developers.cloudflare.com/secrets-store/integrations/workers
- Migrate from Pages to Workers: https://developers.cloudflare.com/workers/static-assets/migrate-from-pages/
- GitHub Pages to Workers: https://developers.cloudflare.com/workers/static-assets/migration-guides/github-pages-to-workers/
- Full-stack on Workers (blog): https://blog.cloudflare.com/full-stack-development-on-cloudflare-workers/
- Static assets billing & limitations: https://developers.cloudflare.com/workers/static-assets/billing-and-limitations
- Static asset limits changelog: https://developers.cloudflare.com/changelog/2025-09-02-increased-static-asset-limits/
- Routes & domains overview: https://developers.cloudflare.com/workers/configuration/routing
- Custom Domains: https://developers.cloudflare.com/workers/configuration/routing/custom-domains/
- Routes: https://developers.cloudflare.com/workers/configuration/routing/routes/index.md
- Route matching: https://developers.cloudflare.com/workers/api/route-matching/
- Worker as origin (None-route exclusion): https://developers.cloudflare.com/cloudflare-for-platforms/cloudflare-for-saas/start/advanced-settings/worker-as-origin
- Placement / Smart Placement: https://developers.cloudflare.com/workers/configuration/placement/
- Placement hints changelog: https://developers.cloudflare.com/changelog/2026-01-22-explicit-placement-hints/
- Rate Limiting binding: https://developers.cloudflare.com/workers/runtime-apis/bindings/rate-limit/
- Rate Limiting GA: https://developers.cloudflare.com/changelog/2025-09-19-ratelimit-workers-ga/
- Workers Builds: https://developers.cloudflare.com/workers/ci-cd/builds
- Git integration: https://developers.cloudflare.com/workers/ci-cd/builds/git-integration/
- Builds limits & pricing: https://developers.cloudflare.com/workers/ci-cd/builds/limits-and-pricing/
- GitHub Actions: https://developers.cloudflare.com/workers/ci-cd/external-cicd/github-actions/
- wrangler-action: https://www.github.com/cloudflare/wrangler-action
- Gradual deployments: https://developers.cloudflare.com/workers/versions-and-deployments/gradual-deployments/
- Versions & deployments: https://developers.cloudflare.com/workers/versions-and-deployments/
- Version affinity: https://developers.cloudflare.com/workers/versions-and-deployments/gradual-deployments/version-affinity/index.md
- Workers pricing: https://developers.cloudflare.com/workers/platform/pricing/
- Workers limits: https://developers.cloudflare.com/workers/platform/limits
- Cron Triggers: https://developers.cloudflare.com/workers/configuration/cron-triggers/
- D1 pricing: https://developers.cloudflare.com/d1/platform/pricing/
- D1 free-tier enforcement: https://developers.cloudflare.com/changelog/post/2026-09-01-d1-free-tier-limit-enforcement/
- R2 pricing: https://developers.cloudflare.com/r2/pricing
- KV limits: https://developers.cloudflare.com/kv/platform/limits
- KV pricing: https://developers.cloudflare.com/kv/platform/pricing
- Workers AI pricing: https://developers.cloudflare.com/workers-ai/platform/pricing/
- Vectorize pricing: https://developers.cloudflare.com/vectorize/platform/pricing/
- AI Search limits & pricing: https://developers.cloudflare.com/ai-search/platform/limits-pricing
- AI Search GA (blog): https://blog.cloudflare.com/ai-search-ga/
- AI Gateway pricing: https://developers.cloudflare.com/ai-gateway/reference/pricing
- Remote MCP server guide: https://developers.cloudflare.com/agents/model-context-protocol/guides/remote-mcp-server/
- Build an MCP server: https://developers.cloudflare.com/agents/guides/build-mcp-server
- Remote MCP on Cloudflare (blog): https://blog.cloudflare.com/remote-model-context-protocol-servers-mcp/
- Browser Rendering limits: https://developers.cloudflare.com/browser-rendering/limits/
- Browser Rendering pricing changelog: https://developers.cloudflare.com/changelog/2025-07-28-br-pricing/
- Durable Objects limits: https://developers.cloudflare.com/durable-objects/platform/limits
- Durable Objects pricing: https://developers.cloudflare.com/durable-objects/platform/pricing
- Queues on free plan: https://developers.cloudflare.com/changelog/2026-02-04-queues-free-plan/
- Queues pricing: https://developers.cloudflare.com/queues/pricing/
- Workflows pricing: https://developers.cloudflare.com/workflows/reference/pricing
- Workflows limits: https://developers.cloudflare.com/workflows/reference/limits
- Analytics Engine pricing: https://developers.cloudflare.com/analytics/analytics-engine/pricing
- Turnstile plans: https://developers.cloudflare.com/turnstile/plans
- Email send bindings: https://developers.cloudflare.com/email-service/configuration/send-bindings/
- Email Routing limits: https://developers.cloudflare.com/email-routing/limits/
- Cloudflare Access: https://www.cloudflare.com/teams-access/
- Zero Trust plans: https://www.cloudflare.com/plans/sase-zero-trust.md
- Web Analytics: https://cloudflare.com/web-analytics
- Web Analytics about: https://developers.cloudflare.com/web-analytics/about/

### Open items / caveats
- Free-plan cron trigger cap: 5 per account on the limits page versus 3 per Worker in other sources. Check before Phase 1.
- Workers Logs retention on Free: 7 days on one page, 3 days in a datasets table. Traces count toward ingestion from 2026-12-01.
- AI Gateway: log rules differ for gateways created after 2026-09-24.
- Workers AI is moving from Neurons to unit-based pricing; the 10k/day free figure is still published.
- `wrangler-action`: `@v3` in the docs versus `@v4` in the index; pin the current major.
- GitHub Pages certificate and DNS-only advice for `gmi.` comes from general practice, not the Cloudflare sources above.
- developers.cloudflare.com was not reachable by WebFetch from this session (network allowlist), so all facts come from search-result excerpts.
