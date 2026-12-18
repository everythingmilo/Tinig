# Changelog

## 2026-12-18 — Corrected research intake
- Owner supplied the intended core research set: Assignment A / RES-002 Duolingo analysis, Assignment B / RES-003 music theory pedagogy and digital curriculum, and Assignment C / RES-004 competitor analysis.
- Corrected source register and active handoff.
- RES-003 is no longer missing; added a review of its five-stage micro-lesson loop, six-stage curriculum, cognitive-load guidance, representation mapping, and open solfege/letter-name choice.
- Identified the earlier expanded Duolingo analysis without a declared document ID as supplemental, not a second RES-002.
- Retained the earlier RES-002 copy as an archived version; the corrected Assignment A upload is authoritative going forward.
- Confirmed corrected Assignment C is byte-identical to the existing repository source input.
- RES-001 remains missing.
- Exact corrected Assignment A and B raw files still need to be copied into GitHub source_inputs/; no claim that this archive step is complete.

## 2026-12-18 — Milestone 3: MVP learning experience specified
- Added a scoped rhythm and pitch learning slice with a mixed capstone challenge.
- Defined a sound/pattern-first lesson loop and touch-first response/feedback requirements.
- Defined observable learning evidence: recognition, discrimination, construction, recall, and transfer.
- Added formative prototype acceptance criteria and explicit limits on interpreting a five-person test.
- Recorded pre-implementation exit gates: browser feasibility, novice prototype testing, lesson specification, and accessibility review.
- No code, stack selection, or technical architecture decision made.

## 2026-12-18 — Milestone 2: First evidence review and product defaults
- Added RS-01 learning-science and music-pedagogy evidence review with limitations and product implications.
- Added RS-03 beginner audience and needs assessment; explicitly marked segment and pain points as hypotheses pending interviews.
- Recorded delegated defaults for the first learner segment, instrument-free interaction, learning outcome, instructional approach, portfolio deployment, and initial device test matrix.
- Updated product strategy baseline and open-question status.
- No technical stack selected and no implementation started.

## 2026-12-18 — Preproduction bootstrap
- Established project control and research structure.
- Preserved supplied research inputs.
- Recorded RES-002 duplicate-ID/path collision and missing RES-001/RES-003.
- Added initial research synthesis and open questions.


## 2026-12-18 — Corrected source archive completed
- Archived the corrected Assignment A (RES-002) and Assignment B (RES-003) raw uploads under `01_RESEARCH/source_inputs/` using their original filenames.
- Fetched both files back from GitHub and verified exact text equality and matching Git blob SHAs against the uploaded sources.
- Marked PRE-010 complete and advanced the active handoff to evidence verification, browser-audio feasibility, and first-lesson prototyping.


## 2026-12-18 — Audio research and first lesson definition
- Added `04_TECHNICAL/BROWSER_AUDIO_FEASIBILITY.md` with official browser autoplay/audio guidance, a provisional native Web Audio recommendation, and a physical-device test checklist. Desk research is not represented as device validation.
- Added `02_PRODUCT/FIRST_RHYTHM_LESSON_SPEC.md` for R1 — Find the Steady Beat, scoped to beat vs. rhythm and organized around RES-003's five instructional phases.
- Updated PRE-006 and PRE-009 to reflect desk-research/spec completion while preserving the outstanding implementation and learner-testing gates; added PRE-011 and PRE-012 for the audio spike and lesson prototype.


## 2026-12-18 — R1 prototype and initial primary-source verification
- Built `prototype/r1/index.html`: responsive, single-file R1 lesson with generated Web Audio pulse/rhythm examples, recognition, beat-marker construction, rhythm-layer selection, feedback, and novel transfer item.
- Fixed and syntax-checked the prototype JavaScript. This is source-level validation only; it has not yet been run in target browsers or on physical devices.
- Added `prototype/r1/README.md` with usage, smoke-test steps, and limitations.
- Added `06_QA_REVIEW/R1_PROTOTYPE_TEST_PLAN.md` with smoke tests, device matrix, and five-person novice protocol.
- Added `01_RESEARCH/workstreams/primary-source-verification.md` with a partial check of MDN Web Audio guidance, Duolingo's 2022 path description, and GIML's audiation definition. Full source audit remains open.
- Updated task statuses and active handoff. Production stack remains unselected; the prototype is not a public release or production implementation.


## 2026-12-18 — Competitor positioning correction
- Added `01_RESEARCH/workstreams/competitor-validation.md` using official product/company sources for Duolingo Music, Perfect Ear, Tenuto, musictheory.net, Teoria, Simply Piano, and Yousician.
- Corrected the unsupported whitespace assumption: Duolingo Music and Perfect Ear already combine multiple parts of Tinig's broad intended scope. Tinig's narrower sound-first, concept-by-concept beginner path is now explicitly a hypothesis to test, not a proven market gap.
- Updated product strategy, task registry, and active handoff. Hands-on competitor workflow testing remains outstanding.

- Refined R1 audio controls: persistent stop button, master volume slider (including pre-play setting), closed AudioContext recovery, mobile header wrapping, and corrected novel-pattern offbeat placement. JavaScript syntax rechecked after changes; browser/device runtime still pending.

- Final static checks after audio/accessibility refinements: JavaScript syntax valid, no duplicate static IDs, no autoplay attribute, and persistent stop/volume controls present. Runtime browser testing remains explicitly pending.
