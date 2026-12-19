# PRE-016 — Claude Start Here

**Project:** Tinig  
**Task:** PRE-016 — revise the R1 rhythm lesson prototype  
**Status:** Owner-authorized handoff  
**Source branch:** `curriculum/pre-014-reconciled-architecture`  
**Repository:** https://github.com/everythingmilo/Tinig

## Your task

Revise the existing single-file R1 proof of concept so it conforms to the revised lesson specification and can proceed to physical-device and five-person novice validation.

This is a bounded prototype revision—not the full Tinig app. Read the complete task handoff first, then inspect the linked source documents and current prototype.

## Read in this order

1. [PRE-016 full implementation handoff](05_EXECUTION/PRE-016_R1_PROTOTYPE_REVISION_HANDOFF.md)
2. [Master project context](00_PROJECT_CONTROL/MASTER_CONTEXT.md)
3. [Agent rules](00_PROJECT_CONTROL/AGENT_RULES.md)
4. [Active handoff and current project status](00_PROJECT_CONTROL/ACTIVE_HANDOFF.md)
5. [Decision log](00_PROJECT_CONTROL/DECISION_LOG.md)
6. [Canonical curriculum architecture](02_PRODUCT/CURRICULUM_ARCHITECTURE.md)
7. [MVP curriculum map](02_PRODUCT/MVP_CURRICULUM_MAP.md)
8. [MVP learning specification](02_PRODUCT/MVP_LEARNING_SPEC.md)
9. [R1 lesson specification — authoritative instructional requirements](02_PRODUCT/FIRST_RHYTHM_LESSON_SPEC.md)
10. [R1 validation plan — acceptance gate and test protocol](06_QA_REVIEW/R1_REVISED_VALIDATION_PLAN.md)
11. [Current R1 prototype HTML — revise this file](prototype/r1/index.html)
12. [Current R1 README — update this file](prototype/r1/README.md)

All links above resolve within this repository and this source branch. If a link does not open, use the repository path and branch shown above.

## Required work and deliverables

Follow the full PRE-016 handoff. Return:
- Updated, complete, runnable `prototype/r1/index.html`.
- Updated `prototype/r1/README.md`.
- A concise implementation report mapped to every acceptance criterion in the R1 validation plan.
- Actual test evidence, with browser/device/version; clearly mark anything not tested.
- Outstanding issues, deviations, and owner decisions required.

## Boundaries

- Work only on R1.
- No full application, new curriculum lessons, accounts, backend, analytics, or mastery engine.
- Do not change product or curriculum decisions silently.
- Do not claim tests you did not perform.
- Do not edit GitHub, commit, push, or merge. Return the deliverables to the project owner for independent review.
- Do not deploy or publish.
- Stop after the implementation handoff.

**Important:** The existing prototype is known not to conform to the revised spec. The old README describes the earlier proof of concept and is not evidence that the current implementation passes. The revised R1 lesson specification and validation plan take precedence.
