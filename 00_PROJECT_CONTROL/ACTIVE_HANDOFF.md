# Active Handoff

**Project:** Tinig  
**Phase:** Preproduction — curriculum architecture complete; R1 revision and validation next  
**Updated:** 2026-12-19  
**Milestone:** PRE-014 reconciled and documented; no production code changed.

## Current source of truth
- `02_PRODUCT/CURRICULUM_ARCHITECTURE.md` — canonical curriculum decisions and rationale.
- `02_PRODUCT/MVP_CURRICULUM_MAP.md` — 13 core lessons, prerequisites, lesson cards, and deferred extensions.
- `02_PRODUCT/MVP_LEARNING_SPEC.md` — product learning promise, constraints, assessment and validation gates.
- `02_PRODUCT/FIRST_RHYTHM_LESSON_SPEC.md` — revised R1 lesson and prototype acceptance criteria.
- `00_PROJECT_CONTROL/DECISION_LOG.md` — delegated defaults D-014 through D-019; all reversible and open to owner override.

## PRE-014 outcome
Claude delivered the completed independent proposal. ChatGPT audited it against the existing product defaults, the repository's focused curriculum-evidence workstream, MVP learning spec, R1 lesson spec, prototype test plan, and actual R1 source. The proposal is preserved as an input; its recommendations were not accepted wholesale.

**Accepted:** braided rhythm/pitch sequence; rhythm-first as a practical default; beat-referenced duration; silent beats; contour before step/leap; relative pitch map as a hypothesis; simple sound-to-rhythm-symbol bridge; no early solfège/note names; independent strands; latched unlocks; low-stakes retrieval and transfer.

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
The current `prototype/r1/index.html` remains a proof of concept. PRE-014's code inspection identified: answer wording leaks, response controls available before full playback, repeat-until-correct attempts on the same item, fixed answer positions, a non-failable construction task, a transfer item that does not meaningfully vary tempo/timbre, a beat-one accent, unequal layer loudness, and rhythm events that never land on beat onsets. It also lacks a visible playing state and uses a blocking alert on audio failure. Do not treat it as mastery evidence or expand it yet.

## Next priorities
1. **PRE-015 — R1 revision and validation handoff:** ChatGPT updates the R1 spec, acceptance criteria, and test script; no code until the spec is reconciled.
2. **PRE-009/PRE-011:** physical-device audio checks on iOS Safari, Android Chrome, desktop Chrome; five-person novice usability/comprehension test after the R1 revision.
3. Complete remaining high-priority primary-source verification and hands-on competitor checks.
4. After R1/curriculum validation, complete design/accessibility and technical architecture; only then assign bounded implementation.

## Guardrails
- No production app implementation yet.
- No production stack selected.
- No public deployment or release authorized.
- No accounts, analytics, or external data collection added.
- Preserve research inputs; do not promote hypotheses to facts.
