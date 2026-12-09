# Pull requests and branches: recommendation (Dec 9, 2026)

Part of the [repo-health audit](AUDIT-2026-12-09.md). Every source below was checked on Dec 9, 2026.

## Recommendation

1. **One purpose per PR, and keep it small.** Aim for a hand-written diff under about 400 lines. Split larger work into a series of PRs.
2. **Keep generated output apart from hand-written changes.** Pipeline output (`site_data/`, `docs/schemas/*`, `docs/data-governance.md` §12, figures) goes in a *data-refresh PR* of its own. Code, SQL and prose go in a separate PR.
3. **Merge within a day or two, or close.** A branch that sits gets out of date with `main` and has to be rebased before it can merge.
4. **Let the ruleset and CI do the review work.** The repo has one maintainer. Keep the ruleset at 0 required approvals, but require `test` *and* `container`. Use the PR template's checklist as a self-review.
5. **Delete head branches automatically after merge.** Turn on *Settings → General → Pull Requests → Automatically delete head branches*.
6. **Tag every release the moment it merges.** A release PR that merges without a `vX.Y.Z` tag leaves the version label pointing at nothing.

## Logic and evidence

| Practice | Why | What this repo shows | Source |
|---|---|---|---|
| Small PRs | Reviewers find fewer defects as a change grows. Google lets reviewers reject a change for size alone, and advises "smaller than you think". A study of about 2,500 reviews at Cisco found the best results at 200–400 lines, with fewer defects found beyond 400. That study comes from SmartBear, a vendor, so treat the number as a rule of thumb. | Release PRs #32 (+183k/−98k lines, 165 files) and #34 (+184k/−98k, 227 files) are far too large to review. | [Google: Small CLs](https://google.github.io/eng-practices/review/developer/small-cls.html); [SmartBear](https://smartbear.com/learn/code-review/best-practices-for-peer-code-review/) |
| Fast review and merge | Google measures the team's speed, not one developer's, and expects review rounds to finish within a day. | PRs #29, #30 and #31 have been open since Nov 19 and now conflict with `main`. | [Google: Speed of code reviews](https://google.github.io/eng-practices/review/reviewer/speed.html) |
| Short-lived branches, small batches | In DORA's research, high performers merge to trunk at least daily on branches that live for hours. Long-lived branches and late merges go with low performance. | 21 remote branches. 11 of them are merged but never deleted. | [DORA: Trunk-based development](https://dora.dev/capabilities/trunk-based-development/); [DORA: Working in small batches](https://dora.dev/capabilities/working-in-small-batches/) |
| Branch protection and required checks | OpenSSF Scorecard scores branch protection in tiers: required PRs, required status checks, then reviewers and code owners. | `.github/rulesets/main.json` requires a PR, an up-to-date `test` check and resolved threads, but not `container`. `CODEOWNERS` is `* @EVO3-Ecosystem`; that only works if it names a user or team, which it needs to before code-owner review can be required. | [OpenSSF Scorecard checks](https://github.com/ossf/scorecard/blob/main/docs/checks.md) |
| Auto-delete head branches | GitHub can delete a PR's branch as soon as it merges, which stops stale branches piling up. | The 11 branches listed below should already have been deleted. | [GitHub Docs: automatic deletion of branches](https://docs.github.com/en/enterprise-cloud@latest/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-the-automatic-deletion-of-branches) |

## Triage on Dec 9, 2026 (recommendations; none applied yet)

### Open PRs

| PR | Branch | State | Recommendation |
|---|---|---|---|
| #36 Bump pip-minor-patch (25 updates) | `dependabot/pip/pip-minor-patch-f60b0b9e71` | Mergeable, CI green, lockfiles only | Merge |
| #31 Dev wiki | `docs/soda-wiki-datamarts-gap` | Conflicts with `main`, 7 files | Rebase and merge; this brings the external wiki into the repo (closes `docs/gap-fixes.md` O2/S1) |
| #30 Datamarts FY2017–FY2027 (draft) | `feat/fy2017-2027-datamarts` | Conflicts with `main`, 17 files | Rebase. Split generated exports into a separate PR from code, then review. It may be superseded by `feat/fy2009-2027-datamarts` |
| #29 Every agency equals All agencies (draft) | `claude/gallant-dijkstra-3crk4x` | Conflicts with `main`, 18 lines | Check against `main`. README L274 says this behaviour shipped in v4.0, so the PR is probably redundant and can be closed |

### Branches safe to delete

Each of these PRs merged, and the branch tip equals the merged head:

`docs/asset-map` (#23), `docs/walkthrough-review-roadmap` (#19), `feat/claims-by-source` (#21), `feat/exec-walkthrough-tab` (#24), `feat/key-findings-rewrite` (#22), `feat/live-fytd-fy2010` (#32), `feat/metrics-registry` (#18), `feat/walkthrough-front-matter` (#20), `fix/fy-alignment-fy2027-partial` (#28), `fix/overview-skipped-year` (#26), `fix/slicer-headline-year` (#25).

### Branches to review before deleting

These hold work that is not on `main`:

| Branch | Ahead of `main` | Notes |
|---|---|---|
| `docs/repo-inventory-refresh-plan` | 4 commits, 3 files (+4 lines) | No PR. Probably small leftovers; open a PR or delete |
| `feat/fy2009-2027-datamarts` | 1 commit, 16 files (+337/−35) | No PR. Compare with #30 before choosing one |
| `docs/readme-stack-top` | 1 commit, README | PR #10 closed unmerged. Delete unless that README layout is still wanted |

### Release line

`release/v4.0.0` (`ffa42f9`) is 1 commit behind `main` (`4ab636b`). There is no `v4.0.0` tag, though `pyproject.toml`, `CITATION.cff` and the CHANGELOG say 4.0.0. Fast-forward the branch, tag `v4.0.0` at `4ab636b`, and publish a GitHub release.
