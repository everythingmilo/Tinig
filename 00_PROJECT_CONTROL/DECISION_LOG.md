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
| D-007 | MVP outcome: hear, distinguish, represent, and reconstruct simple rhythmic and tonal patterns, connecting sound to basic notation/terminology. | DELEGATED DEFAULT | Expresses the intended theory/ear-training bridge. |
| D-008 | Sound/pattern first, then representation/terminology; guided discrimination, retrieval/construction, transfer, and spaced review. | DELEGATED DEFAULT | Evidence-informed design hypothesis; exact sequence requires testing. |
| D-009 | First release is a single-user portfolio-grade web product; no accounts or cross-device sync. | DELEGATED DEFAULT | Minimizes scope and backend/privacy complexity. |
| D-010 | Initial device test matrix: iOS Safari, Android Chrome, desktop Chrome. | DELEGATED DEFAULT | Reflects responsive touch-first direction; support claims await testing. |
| D-011 | Do not adopt Gordon's Music Learning Theory as a complete curriculum; use audiation/sound-before-symbol as one input among several. | DELEGATED DEFAULT | Avoids over-reliance on one framework. |
| D-012 | Add a dedicated curriculum-architecture milestone before full application implementation. | DELEGATED PROCESS DECISION | Current curriculum is an outline plus one detailed lesson; prerequisites, outcomes, assessment, mastery, and review need specification. |
| D-013 | Claude's immediate task is an independent curriculum-architecture proposal/review, not coding or editing shared source-of-truth documents. | DELEGATED WORKFLOW DECISION | Uses Claude now without inviting premature implementation or conflicting edits. |

## Pending / later decisions
- Exact lesson count, duration, unit sequence, and assessment thresholds.
- Solfege/note naming and pitch representation conventions.
- Final browser support promise after real-device testing.
- Visual identity, tone, and mascot (if any).
- Technical stack and audio implementation after feasibility work.
- Any public multi-user, account, analytics, or community features.
