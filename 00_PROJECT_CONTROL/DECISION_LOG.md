# Decision Log

Decisions are classified as OWNER-APPROVED, DELEGATED DEFAULT, or PENDING. Delegated defaults may be changed by the owner and must not be misrepresented as explicit owner approval.

| ID | Decision | Status | Rationale |
|---|---|---|---|
| D-001 | Project/app/repository name: Tinig. | OWNER-APPROVED | Explicit owner instruction. |
| D-002 | Beginner audience; music theory + ear training; responsive web; playful guided experience; touch-first. | OWNER-APPROVED DIRECTION | Explicit project direction. |
| D-003 | Duolingo is an interaction reference, not a source for copied branding/assets. | OWNER-APPROVED | Original identity/assets required. |
| D-004 | Primary MVP learner: self-directed absolute beginner / near-beginner who wants to understand music and develop listening skills without committing to instrument performance. | DELEGATED DEFAULT | Coherent initial learner hypothesis; direct validation remains needed. |
| D-005 | MVP does not require a physical instrument, microphone, or MIDI. | DELEGATED DEFAULT | Accessible interaction model; target-device feasibility remains to be tested. |
| D-006 | MVP excludes instrument-performance instruction and assessment. | DELEGATED DEFAULT | Focus is theory + ear training. |
| D-007 | MVP outcome: hear, distinguish, represent, and reconstruct simple rhythmic and tonal patterns; connect sound to basic terminology, a bounded rhythm-notation vocabulary, and a relative pitch map. | DELEGATED DEFAULT — clarified 2026-12-19 | Preserves the theory/ear-training bridge without implying full staff-reading or note-name competence. Owner review remains welcome. |
| D-008 | Sound/pattern first, then representation/terminology; guided discrimination, construction/retrieval, fresh-example transfer, and spaced/interleaved review. | DELEGATED DEFAULT | Evidence-informed design hypothesis; exact sequence and review cadence require testing. |
| D-009 | First release is a single-user portfolio-grade web product; no accounts or cross-device sync. | DELEGATED DEFAULT | Minimizes scope and backend/privacy complexity. |
| D-010 | Initial device test matrix: iOS Safari, Android Chrome, desktop Chrome. | DELEGATED DEFAULT | Reflects responsive touch-first direction; support claims await testing. |
| D-011 | Do not adopt Gordon's Music Learning Theory as a complete curriculum; use audiation/sound-before-symbol as one input among several. | DELEGATED DEFAULT | Avoids over-reliance on one framework. |
| D-012 | Add a dedicated curriculum-architecture milestone before full application implementation. | DELEGATED PROCESS DECISION — complete | Curriculum architecture is now documented before full application implementation. |
| D-013 | Claude's immediate task is an independent curriculum-architecture proposal/review, not coding or editing shared source-of-truth documents. | DELEGATED WORKFLOW DECISION — complete | Claude delivered PRE-014; ChatGPT reconciled it into canonical docs. |
| D-014 | Use a braided rhythm/pitch sequence with independent strand navigation; start the recommended path with rhythm because R1 exists, not because research proves rhythm-first. | DELEGATED DEFAULT | Practical, reversible sequence hypothesis; novice testing required. |
| D-015 | MVP core = 13 lessons; R7 (expanded rhythm symbols) and P6 (clef-less staff) are deferred; M2 is an optional integrated capstone. | DELEGATED DEFAULT | Controls authoring scope and avoids presenting a clef-less staff as conventional pitch notation. |
| D-016 | Use simple lesson progress states and mixed evidence (recognition/discrimination plus construction and fresh-example transfer); do not implement chance-adjusted scoring or a statistical mastery engine in MVP. | DELEGATED DEFAULT | Proposal's guess-probability classes and thresholds are unvalidated and over-complex for the personal MVP. |
| D-017 | Use brief, skippable review and interleaving; do not hard-code 2/7/21-day intervals or demote/lock learners based on a missed review. | DELEGATED DEFAULT | Spacing evidence supports revisiting, not a universal interval for Tinig's micro-skills. |
| D-018 | Use neutral relative-pitch language and a position-based pitch map; defer solfège, note names, clefs, and standard pitch staff notation. | DELEGATED DEFAULT | Evidence does not identify a best system for this audience; avoid an incomplete clef-less staff. |
| D-019 | Treat current R1 HTML as a proof of concept only; revise its assessment, audio cues, playback state, and remediation before novice validation. | DELEGATED DEFAULT | PRE-014 code inspection found answer leaks, repeat-until-correct scoring, non-failable construction, and unintended audio cues. |

## Pending / later decisions
- Whether rhythm notation plus a relative pitch map sufficiently satisfies the owner's intended meaning of “basic notation” for MVP.
- Whether R7's half-note/rest symbols should be added after R6 testing.
- Whether the optional integrated capstone should become a required course-completion step.
- Exact lesson duration, review cadence, and any future mastery thresholds after learner testing.
- Final browser support promise after real-device testing.
- Visual identity, tone, and mascot (if any).
- Technical stack and audio implementation after feasibility work.
- Any public multi-user, account, analytics, or community features.
