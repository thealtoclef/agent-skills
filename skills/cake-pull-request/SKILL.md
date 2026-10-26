---
name: cake-pull-request
description: Provides the Cake pull request standard — Jira-ticket branch names, ticket-prefixed commits and titles, and a five-section PR description (Description, Changes, Pre-merge checks, Post-deploy checks, Rollback). Use only for repositories in the cake-digital-bank GitHub organization, when asked to create a branch, commit, open or update a pull request, or write a PR description. Do not use for repositories owned by any other organization or user.
---

# Cake Pull Request

Every change traces back to a Jira ticket. The ticket ID drives the branch,
the commit subject, and the PR title; the ticket content drives the PR
description.

## Scope

This skill applies **only** to repositories owned by the
[`cake-digital-bank`](https://github.com/cake-digital-bank) GitHub
organization. Before applying it, confirm the owner:

```sh
gh repo view --json owner -q .owner.login   # must print: cake-digital-bank
```

If the repository belongs to any other organization or user (forks
included), do not use this skill; follow that repository's own conventions.

## 1. Gather context first

- **Jira ticket** — fetch with the Atlassian MCP (`getJiraIssue`, include
  `comment` and `issuelinks` fields). Read the description, comments, and
  linked issues. If the MCP is unavailable, ask the user for the ticket
  content; never invent it.
- **Root ticket** — read it from the fetched ticket's `issuelinks` (e.g. a
  "clones" / "is cloned by" link). If the ticket has such a link, the PR must
  link both tickets; if it has none, there is no root ticket — don't ask.
- **Reference PRs** — when the user points to an example or related PR, read
  it with the GitHub CLI: `gh pr view <n> -R <owner/repo> --json title,body,files`.
- **Repo rules** — read the repo's `CLAUDE.md` / `CONTRIBUTING` / PR
  template. Repo-local conventions override this skill where they conflict.

## 2. Branch and commit

- Sync before branching: `git fetch origin && git checkout main && git pull --ff-only origin main`.
- **Branch** = ticket ID, e.g. `DATA-5284`. If the repo requires a suffix,
  use `DATA-5284-short-description` (`-`, never `:`).
- **Commit subject** = `<TICKET>: <imperative summary>`, e.g.
  `DATA-5284: add Sales Portal BigQuery datasets to raisin prod`.
- **PR title** = same format as the commit subject.
- Keep one PR per cluster/service/concern. Changes in another repo get their
  own PR on the same ticket (see §4).

## 3. PR description

Five sections, in this order. Compact: no preamble, no filler.

```markdown
## Description
<1–2 sentences: what changes and why (business reason from the ticket).>
Ticket: [<TICKET>](<jira url>), cloned from root ticket [<ROOT>](<jira url>).
<Companion PR: <owner/repo>#<n>, if any.>

## Changes
- `<path>`: <what changed, compact>
- **<Group A>** (<origin/justification>):
  - `<item>` → `<target>`
- **<Group B>** (<origin/justification>):
  - `<item>` → `<target>`
- No change to <adjacent things a reviewer might worry about>.

## Pre-merge checks
- [x] <dependency verified, with evidence, e.g. `owner/repo#n` merged (`sha`)>
- [ ] <remaining blocker>

## Post-deploy checks
- [ ] <service healthy after rollout>
- [ ] <smoke test of the actual change>

## Rollback
<Concrete steps: what to revert, in what order relative to companion PRs,
and whether data/migrations need handling.>
```

### Section rules

**Description** — always link the ticket, the root ticket when one exists,
and any companion PR.

**Changes** — bullets, grouped when items have different provenance. When
some items skip the normal flow (e.g. added straight to prod without
non-prod testing), say so explicitly, give the reason from the ticket, and
name who confirmed or requested it. Items that went through the normal
flow should say what was verified and by whom.

**Pre-merge checks** — only things that must hold *before* merge and that
are in this PR's scope:

- Include: companion/dependency PRs merged, their sync or CD finished,
  required access granted. Tick an item only after verifying it (`gh pr view`,
  `gh run list`, `git log origin/main`), and cite the PR number or commit SHA.
- Exclude: concerns owned by other teams (e.g. data content or how consumers
  use a dataset), and anything uncertain that the post-deploy checks will
  surface anyway.
- Do not add checks that the GitOps pipeline/controllers apply something —
  assume the platform does its job.
- If every item is ticked, the section stays with its ticked items.

**Post-deploy checks** — observable after rollout: the workload starts
cleanly, and a smoke test exercises the actual change.

**Rollback** — actionable steps, not "revert if needed". With companion PRs,
state the order (usually reverse of the merge order) and why.

## 4. Cross-repo changes

When a change needs a companion PR in another repo (e.g. IAM grants before
config that uses them):

1. Sync that repo's `main` first, then branch with the same ticket.
2. Follow that repo's own rules (generated files, CI conventions).
3. Link the PRs both ways and state the merge order in Pre-merge checks.
4. When the dependency merges, update the dependent PR: tick the item and add
   the merge SHA (and the sync commit SHA, if a bot propagates it).

## 5. Editing an existing PR description

Change only the affected lines; keep the rest verbatim:

```sh
gh pr view <n> --json body -q .body > /tmp/body.md
# edit /tmp/body.md
gh pr edit <n> --body-file /tmp/body.md
```

Re-read the body afterwards to confirm the edit landed.

## Example

From [cake-digital-bank/control-plane#56339](https://github.com/cake-digital-bank/control-plane/pull/56339):

```markdown
## Description
Add 4 Sales Portal (VNP) BigQuery datasets to the `vnpost` catalog of raisin
prod so Lens Production can serve the VNP partner dashboards.
Ticket: [DATA-5284](https://cakedigitalbank.atlassian.net/browse/DATA-5284), cloned from root ticket [DSR-3015](https://cakedigitalbank.atlassian.net/browse/DSR-3015).

## Changes
- `platform-as-se1-prod/raisin/raisin/config.yaml`:
  - Add `bigquery` data source (billing project `cake-user-adhoc`), same as non-prod.
  - Add a `bigquery` definition to the `vnpost` catalog.
- **Promoted from non-prod (2 models)** — tested on non-prod (`bef-cake-sandbox`); BU PIC confirmed on Stage:
  - `fact_vnpost_term_deposit_balance` → `bef-cake-prod.befinancial_data.fact_vnpost_term_deposit_balance`
  - `fact_vnpost_term_deposit_balance_by_date` → `bef-cake-prod.befinancial_data.fact_vnpost_term_deposit_balance_by_date`
- **Added directly to prod (2 models)** — not on non-prod: BI needs them for the BU, but no mock data exists on non-prod:
  - `fact_vnpost_lending_detail` → `bef-cake-prod.befinancial_data.fact_vnpost_lending_detail`
  - `fact_vnpost_lending_repayment` → `bef-cake-prod.befinancial_data.fact_vnpost_lending_repayment`
- No change to image, values, auth providers, or `catalogs_boundary`.

## Pre-merge checks
- [x] cake-digital-bank/bigquery-access-control#4271 merged (`695ca2b`). It grants `raisin@platform-as-se1-prod`:
  - `roles/bigquery.dataViewer` on the 4 tables.
  - Job execution on billing project `cake-user-adhoc`.
- [x] CD synced the grants to control-plane (`9e1d3e2`).

## Post-deploy checks
- [ ] raisin pods start cleanly with the new config.
- [ ] Query the 4 models in the `vnpost` catalog via Lens prod.

## Rollback
Revert this PR: removes the `bigquery` data source and the `bigquery`
definition in `vnpost`. ArgoCD re-syncs the ConfigMap and restarts raisin.
No migration or data change.
```
