# Active Handoff

**Project:** Tinig  
**Phase:** Preproduction — curriculum architecture complete; R1 prototype revision next  
**Updated:** 2026-12-19  
**Milestone:** PRE-014 reconciled; PRE-015 R1 specification and validation package complete; no production code changed.

## Current source of truth
- `02_PRODUCT/CURRICULUM_ARCHITECTURE.md` — canonical curriculum decisions and rationale.
- `02_PRODUCT/MVP_CURRICULUM_MAP.md` — 13 core lessons, prerequisites, lesson cards, and deferred extensions.
- `02_PRODUCT/MVP_LEARNING_SPEC.md` — product learning promise, constraints, assessment and validation gates.
- `02_PRODUCT/FIRST_RHYTHM_LESSON_SPEC.md` — revised R1 instructional specification and prototype acceptance criteria.
- `06_QA_REVIEW/R1_REVISED_VALIDATION_PLAN.md` — physical-device matrix and five-person novice test protocol.
- `05_EXECUTION/PRE-016_R1_PROTOTYPE_REVISION_HANDOFF.md` — bounded Claude implementation handoff.
- `00_PROJECT_CONTROL/DECISION_LOG.md` — delegated defaults D-014 through D-019; all reversible and open to owner override.

## PRE-014 outcome
Claude delivered the completed independent proposal. ChatGPT audited it against the existing product defaults, the repository's focused curriculum-evidence workstream, MVP learning spec, R1 lesson spec, prototype test plan, and actual R1 source. The proposal was not accepted wholesale.

**Accepted:** braided rhythm/pitch sequence; rhythm-first as a practical default; beat-referenced duration; silent beats; contour before step/leap; relative pitch map as a hypothesis; bounded sound-to-rhythm-symbol bridge; no early solfège/note names; independent strands; latched unlocks; construction and fresh-example transfer.

**Simplified or deferred:** 13 core lessons rather than 15; R7 and P6 deferred; no clef-less staff; no separate ten-item unit exams; no nine-item Prove block; no chance-adjusted score, guess-probability classes, rolling evidence ledger, or five-state mastery model; no fixed 2/7/21-day schedule. M2 is an optional integrated capstone. See the architecture doc for the full reconciliation.

## Research/evidence boundary
- CE-01 through CE-09 remain the canonical evidence identifiers; Claude's reconstructed VE register is not adopted.
- Sound-before-symbol is a defensible design principle, not a universal rule.
- Notation misconceptions support explicit teaching; visual pitch-map evidence supports testing a scaffold, not claiming durable transfer.
- Spacing and retrieval evidence supports revisiting and low-stakes recall, not fixed thresholds/intervals for Tinig.
- Rhythm-first and braided sequencing are hypotheses; no reviewed evidence settles the optimal order.
- Supplied RES-002/003/004 reports remain research inputs, not independent proof.
- No novice learner or physical-device test has been completed. Learning efficacy is unknown.

## R1 status
The current `prototype/r1/index.html` remains a proof of concept and does not conform to the revised specification. Code inspection found answer leaks, fixed answer positions, repeat-until-correct on the same items, non-failable construction, weak transfer, unintended loudness/register/accent/onset cues, and no meaningful visible playing state. It also uses a blocking alert on audio failure.

PRE-015 is complete:
- Revised `FIRST_RHYTHM_LESSON_SPEC.md`.
- Added `06_QA_REVIEW/R1_REVISED_VALIDATION_PLAN.md`.
- Added `05_EXECUTION/PRE-016_R1_PROTOTYPE_REVISION_HANDOFF.md`.

## Next priorities
1. PRE-016 is now authorized for Claude handoff using the read-only source branch `curriculum/pre-014-reconciled-architecture`; the architecture PR #1 remains draft and unmerged.
2. Claude revises `prototype/r1/index.html` only and returns the updated HTML, README, requirement-mapped report, and actual test evidence. Claude must not edit GitHub, push commits, merge a PR, or deploy.
3. After the revised build is returned, run physical-device checks on iOS Safari, Android Chrome, and desktop Chrome.
4. Run five-person novice usability/comprehension sessions using the revised validation plan.
5. After R1/curriculum validation, complete design/accessibility and technical architecture; only then assign bounded full-app implementation.

## Guardrails
- No production app implementation yet.
- No production stack selected.
- No public deployment or release authorized.
- No accounts, analytics, or external data collection added.
- Preserve research inputs; do not promote hypotheses to facts.
