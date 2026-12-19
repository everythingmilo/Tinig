# PRE-014 — Tinig Curriculum Architecture Assignment

**Status:** Complete — reconciled by ChatGPT on 2026-12-19  
**Accountable owner:** ChatGPT project orchestrator  
**Independent reviewer/proposer:** Claude  
**Phase:** Preproduction  
**Constraint during Claude assignment:** No production coding and no direct edits to shared source-of-truth documents. This constraint was respected.

## Purpose
Turn Tinig's current MVP topic outline into a coherent, beginner-first curriculum architecture that can guide product design and later implementation. Tinig is a learning course delivered through a playful game-like interface, not a collection of disconnected quizzes.

## Read first
1. 00_PROJECT_CONTROL/MASTER_CONTEXT.md
2. 00_PROJECT_CONTROL/AGENT_RULES.md
3. 00_PROJECT_CONTROL/ACTIVE_HANDOFF.md
4. 00_PROJECT_CONTROL/DECISION_LOG.md
5. 01_RESEARCH/RESEARCH_PLAN.md
6. 01_RESEARCH/SOURCE_REGISTER.md
7. 01_RESEARCH/SYNTHESIS.md
8. 01_RESEARCH/workstreams/learning-pedagogy.md
9. 01_RESEARCH/workstreams/pedagogy-curriculum-review.md
10. 01_RESEARCH/workstreams/competitor-validation.md
11. 02_PRODUCT/PRODUCT_STRATEGY_DRAFT.md
12. 02_PRODUCT/MVP_LEARNING_SPEC.md
13. 02_PRODUCT/FIRST_RHYTHM_LESSON_SPEC.md

Read the actual source reports RES-002, RES-003, and RES-004 where available. Treat them as research inputs, not automatically verified facts.

## Current starting point
The provisional MVP outline currently includes:
- Rhythm: beat vs. rhythm; long/short duration; subdivision; simple rhythm notation; transfer.
- Pitch/tonal patterns: high/low; melodic direction; step/leap; visual pitch representation; transfer.
- Mixed rhythm-and-pitch capstone.
- R1 "Find the Steady Beat" is fully specified and has a working HTML prototype. The owner reports it works well in their browser. Formal device and beginner-user validation remain open.

This is an outline, not a complete course. Do not assume the existing order is optimal; critique it.

## Product constraints
- Beginner / near-beginner, no assumed notation knowledge.
- Music theory + ear training; no instrument-performance instruction in MVP.
- No physical instrument, microphone, or MIDI required.
- Responsive browser web app, touch-first; mouse/keyboard support.
- Sound/pattern-first learning, progressively introduced visual representation and terminology.
- Lesson tasks should connect listening, discrimination, representation, retrieval/construction, and transfer.
- Audio controls, replay, calm retries, accessible touch targets, and explanatory feedback.
- Avoid punitive streak/energy systems, XP farming, and mastery-by-multiple-choice alone.
- Keep MVP realistically buildable as a personal portfolio-grade product.
- Duolingo is a progression/interaction reference only; do not copy its brand assets, characters, or proprietary content.
- Do not claim Tinig is first/only in theory + ear training; competitor research disproves that broad claim.

## Your assignment
Produce an independent curriculum architecture proposal that addresses:

### A. Course architecture
- Recommend the course's major stages/units and their learning purpose.
- Show a clear beginner progression from no prior knowledge toward the MVP learning outcomes.
- Identify prerequisites/dependencies and explain why each concept comes before the next.
- Keep rhythm and pitch strands coherent: recommend whether to teach them in parallel, sequentially, or in carefully designed alternation, and explain trade-offs.
- Identify where concepts should be integrated rather than isolated.
- Distinguish the fully specified MVP path from a longer-term roadmap.

### B. Lesson-level map
For every MVP lesson, specify:
- Unit and lesson ID/title.
- Prerequisite(s).
- One primary observable learning objective.
- Supporting knowledge/skills.
- Core listening target.
- Representation introduced (if any) and why at that point.
- Exercise families (recognition, discrimination, construction, recall, transfer).
- Likely misconceptions and distractor logic.
- Feedback/retry/remediation approach.
- Evidence required to progress.

Do not write hundreds of individual questions. Specify reusable exercise patterns and example-generation constraints.

### C. Reusable lesson blueprint
Recommend a repeatable instructional structure based on:
- Aural hook/anchor.
- Attention cue and contrastive discovery.
- Guided recognition/discrimination.
- Retrieval/construction.
- Representation and terminology at the right time.
- Novel transfer.
- Later review.

Explain which phases are essential, which can be combined, and how lesson length should be determined rather than assumed.

### D. Assessment and progression
- Define mastery evidence beyond correct multiple-choice answers.
- Propose provisional progression thresholds and explain their limitations.
- Define retries, hints, remediation, and when to revisit a concept.
- Propose spaced/interleaved review logic without punitive mechanics.
- Explain how the app should distinguish a lucky guess from understanding.
- Define how the capstone tests integrated learning.

### E. Pedagogical choices requiring recommendations
Address:
- Relative pitch map vs. staff-first introduction.
- Solfege vs. letter names vs. neutral relative-pitch language, including recommended MVP default.
- Rhythm notation scope and order (beat, duration, subdivision, note values, rests).
- When to introduce meter/time signatures, if at all in MVP.
- Whether pitch and rhythm should be interleaved from the beginning or taught in separate foundations first.
- How to prevent cognitive overload and avoid teaching labels before learners can hear the concept.

### F. Evidence and uncertainty
- Separate FACT, FINDING, INTERPRETATION, RECOMMENDATION, ASSUMPTION, UNKNOWN, and CONFLICT.
- Cite sources for empirical/pedagogical claims with enough metadata to verify them.
- Prefer primary research, recognized music-education sources, and authoritative documentation.
- Do not treat Duolingo's own product description as proof of learning efficacy.
- Do not generalize language-learning or math-learning results to music without labeling them as adjacent-domain evidence.
- Identify where evidence is weak and the proposal is a design hypothesis.
- Do not invent citations, participant results, or validation.

## Deliverable format
Return one standalone Markdown document named:
**PRE-014_CLAUDE_CURRICULUM_ARCHITECTURE_PROPOSAL.md**

Suggested sections:
1. Executive recommendation
2. Learner and learning outcomes
3. Course map (table or Mermaid diagram)
4. Prerequisite/dependency map
5. Detailed MVP lesson progression
6. Reusable lesson blueprint
7. Exercise pattern library
8. Assessment/mastery/progression/review model
9. Representation and terminology decisions
10. Long-term course roadmap (clearly outside MVP)
11. Evidence register and confidence
12. Risks, open questions, and recommended validation
13. Changes recommended to current outline

## Quality bar / acceptance criteria
- A complete, internally consistent MVP progression; not just a list of topics.
- Every lesson has an observable outcome and prerequisites.
- Clear links between listening and theory representation.
- Reusable exercise patterns are specific enough for later implementation.
- Mastery and review rules are actionable but explicitly provisional.
- MVP scope is bounded; long-term topics are not silently pulled into MVP.
- Research claims are traceable and limitations are explicit.
- Explicitly challenge the current outline where appropriate.
- No implementation code, no visual redesign, no direct repo edits.

## Stop condition
Stop after delivering the standalone Markdown proposal and a concise handoff summary. Do not start implementation, edit repository files, or silently modify product decisions. ChatGPT will review, reconcile, and integrate accepted recommendations into the canonical project documentation.


## Reconciliation close-out — 2026-12-19

**Status: PRE-014 COMPLETE.** Claude delivered the completed independent proposal. ChatGPT audited it against the current product defaults, the repository's focused curriculum-evidence workstream, MVP learning spec, R1 lesson spec, QA plan, and actual R1 source.

**Accepted:** braided rhythm/pitch sequence; beat-referenced duration; silent beats; contour before adjacent-move/skip; relative pitch map as a hypothesis; bounded rhythm notation; neutral relational pitch language; independent strands; latched unlocks; construction and fresh-example transfer; low-stakes review.

**Simplified/deferred:** 13 core lessons rather than 15; R7 and P6 deferred; no clef-less staff; no separate ten-item unit exams; no nine-item prove block; no guess-probability classes, chance-adjusted score, rolling ledger, or five-state statistical mastery model; no fixed 2/7/21-day review schedule; M2 is an optional integrated capstone.

**Canonical deliverables:** `02_PRODUCT/CURRICULUM_ARCHITECTURE.md`, `02_PRODUCT/MVP_CURRICULUM_MAP.md`, updated `MVP_LEARNING_SPEC.md` and `FIRST_RHYTHM_LESSON_SPEC.md`.

**R1 finding:** current HTML is a proof of concept, not validated lesson evidence. Code inspection found answer leaks, fixed answer positions, repeat-until-correct on the same items, non-failable construction, weak transfer, unintended loudness/register/accent/onset cues, and no meaningful visible playing state. The R1 specification now records revision requirements; no code was changed.

**Validation boundary:** the architecture is a delegated working default, not validated with learners. The evidence review is focused, not systematic. Claude's reconstructed VE identifiers were not adopted; CE-01–CE-09 remain the project's traceable evidence references. No physical-device test, novice test, production implementation, or deployment was performed.

**Next:** PRE-015 — revise R1 and prepare a practical validation handoff. Do not begin full application implementation until R1/device/novice validation and design/technical gates are satisfied.
