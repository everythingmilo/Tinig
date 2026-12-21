# Tinig Production Tracker

A dependency-free static dashboard for the Tinig project's production status.

## Run locally
Open `index.html` in a modern browser. No build step, package manager, backend, or API credentials are required.

## Hosting
Designed for GitHub Pages from the repository root. If Pages is configured for GitHub Actions, the included workflow can publish it. The canonical Pages URL is normally `https://everythingmilo.github.io/Tinig/` unless a custom domain is configured.

## Updating project data
- Task data is in the `tasks` array in the inline script in `index.html`.
- Update the overview counts, roadmap phase notes, handoffs, and recent activity when the source-of-truth records change.
- Keep the snapshot date current.
- Distinguish repository-backed facts from updates that have not yet been committed.
- Never infer dates, owners, approvals, or progress percentages.
- Qualitative phase bars are explicitly estimates, not calculated task completion.

## Current snapshot
Prepared 21 December 2026. The tracker reflects repository records on `curriculum/pre-014-reconciled-architecture` plus the PRE-016 review and proposed PRE-017 direction from the 20–21 December project conversation. Those newer review updates are not yet committed to the project registry.

## Scope
This is a read-only project dashboard. It does not edit GitHub, sync live data, manage agent work, or change the Tinig learner prototype. GitHub remains the source of truth.
