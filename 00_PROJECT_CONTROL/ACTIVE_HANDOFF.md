# Active Handoff

**Project:** Tinig  
**Phase:** Preproduction — curriculum architecture and MVP validation  
**Updated:** 2026-12-18  
**Milestone:** R1 owner smoke-test passed; curriculum architecture is the next P0 workstream

## Corrected research intake
The intended core set is Assignment A / RES-002 Duolingo Product & Learning Experience Analysis, Assignment B / RES-003 Music Theory Pedagogy & Interactive Digital Lesson Design, and Assignment C / RES-004 Competitor Analysis. The corrected A/B source files are archived and hash-verified in the repository. The earlier RES-002 version is retained as an archive; the expanded Duolingo report without an ID is supplemental. RES-001 remains missing and is non-blocking.

## Current repository and product state
- Product strategy and MVP learning specification are delegated working defaults, not validated learning-efficacy claims.
- Curriculum currently exists as an MVP outline, not a complete course: rhythm A1–A5, pitch/tonal B1–B5, and a mixed capstone are mapped at topic/outcome level.
- R1, “Find the Steady Beat,” has a detailed lesson specification and a working HTML/CSS/JS proof of concept using Web Audio API.
- The owner reports the R1 HTML prototype works well in their browser. This is recorded as an owner smoke test only; it does not establish cross-device compatibility or beginner learning outcomes.
- No production stack has been selected.
- Formal tests on physical iOS Safari, Android Chrome, desktop Chrome, and with novice learners remain outstanding.
- Competitor review corrects the unsupported assumption that no existing product combines gamified music learning, theory, and ear training. Tinig's narrower positioning remains a hypothesis.

## Curriculum baseline
- Rhythm: beat vs. rhythm; long/short duration; subdivision; simple rhythm notation; transfer.
- Pitch: high/low; melodic direction; step/leap; visual pitch representation; transfer.
- Capstone: combine simple rhythm and tonal contour.
- Lesson logic: aural anchor → contrast → guided recognition → recall/construction → contextual capstone, with retrieval and spaced review.
- This is a provisional outline. The complete course map, prerequisites, detailed lesson objectives, exercise banks, mastery rules, review schedule, and long-term progression remain to be designed.

## Current priorities
1. **PRE-014 — Curriculum architecture (P0):** define the coherent beginner journey, prerequisites, lesson-level outcomes, exercise/assessment patterns, mastery rules, review model, and MVP vs. long-term boundary.
2. **PRE-009/PRE-011 — R1 validation:** complete target-device checks and five-person novice usability/comprehension sessions.
3. Continue priority source verification and hands-on competitor workflow review.
4. After curriculum and interaction requirements stabilize, complete design/technical architecture and assign Claude primary implementation work.

## Multi-agent workflow
- ChatGPT is accountable for integrating the curriculum and maintaining source-of-truth documentation.
- Claude's immediate assignment is a bounded, independent curriculum-architecture proposal/review (PRE-014), not implementation or code changes.
- Claude should return a standalone Markdown proposal for review; do not directly edit shared project documents during this task.
- After PRE-014 and design/technical gates, Claude can take bounded implementation tasks with explicit acceptance criteria.

## Risks and limitations
- Supplied reports are research inputs, not independently verified evidence.
- No direct learner interviews or formal novice testing have been run.
- Owner browser smoke-test is not equivalent to device compatibility testing.
- Learning efficacy is unknown.
- No production stack or public deployment is approved.
