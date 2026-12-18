# Decision Log

Decisions are classified as **OWNER-APPROVED**, **DELEGATED DEFAULT**, or **PENDING**. The owner has delegated routine product and preproduction decisions to the ChatGPT project orchestrator; delegated defaults may be changed by the owner at any time. Do not misrepresent a provisional default as user-approved fact.

| ID | Decision | Status | Rationale |
|---|---|---|---|
| D-001 | Project, app, and repository name: Tinig. | OWNER-APPROVED | Explicit owner instruction. |
| D-002 | Beginner audience; music theory + ear training; responsive web; playful guided experience; touch-first. | OWNER-APPROVED DIRECTION | Explicit project direction. |
| D-003 | Duolingo is an interaction reference, not a source for copied branding/assets. | OWNER-APPROVED | Original product identity required. |
| D-004 | Primary MVP learner: self-directed absolute beginner / near-beginner who wants to understand music and develop listening skills without committing to instrument performance. | DELEGATED DEFAULT | Narrow enough to design a coherent first experience; evidence supports guided structure for novices, but target segment still needs interviews. |
| D-005 | MVP does not require a physical instrument, microphone, or MIDI device. | DELEGATED DEFAULT | Keeps the first web learning experience accessible and testable; browser-generated audio and virtual response controls are the proposed interaction model. Technical feasibility remains to be tested. |
| D-006 | MVP excludes instrument-performance instruction and performance assessment. | DELEGATED DEFAULT | Product focus is theory + ear training, not a virtual instrument tutor. |
| D-007 | MVP learning outcome: learner can hear, distinguish, represent, and reconstruct simple rhythmic and tonal patterns, connecting sound to basic notation/terminology. | DELEGATED DEFAULT | Directly expresses the intended bridge between ear training and theory; measurable through recognition, construction, and transfer tasks. |
| D-008 | Instructional sequence: sound/pattern first, then notation and terminology; guided discrimination → retrieval/construction → transfer; spaced review. | DELEGATED DEFAULT | Consistent with music pedagogy frameworks and learning-science evidence reviewed in RS-01; exact implementation must be tested. |
| D-009 | First release is a single-user portfolio-grade web product; no account system or cross-device sync in MVP. Progress can be stored locally if persistence is needed. | DELEGATED DEFAULT | Minimizes backend, privacy, and delivery complexity for the stated portfolio ambition. Revisit if public multi-user launch becomes a goal. |
| D-010 | Prioritize mobile web (iOS Safari and Android Chrome) plus desktop Chrome for initial compatibility testing; responsive behavior required. | DELEGATED DEFAULT | Touch-first responsive direction; validate audio behavior on real devices before support claims. |
| D-011 | Do not adopt Gordon's Music Learning Theory as a complete curriculum. Use audiation and sound-before-symbol as useful pedagogical inputs, triangulated with other evidence. | DELEGATED DEFAULT | Framework is useful but not exclusive; construct and measurement debates remain. |

## Pending / later decisions
- Exact lesson count, duration, unit sequence, and assessment thresholds.
- Whether to support alternate note naming / solfege systems in the first release.
- Final browser support promise after real-device testing.
- Visual identity, tone, and mascot (if any).
- Technical stack and audio implementation after feasibility work.
- Any public multi-user, account, analytics, or community features.

