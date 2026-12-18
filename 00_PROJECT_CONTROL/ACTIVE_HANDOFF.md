# Active Handoff

**Project:** Tinig  
**Phase:** Preproduction — MVP validation  
**Updated:** 2026-12-18  
**Milestone:** R1 first working prototype built; research and device validation ongoing

## Corrected research intake
The project owner supplied the intended three-document set:
- Assignment A — RES-002: Duolingo Product & Learning Experience Analysis.
- Assignment B — RES-003: Music Theory Pedagogy & Interactive Digital Lesson Design.
- Assignment C — RES-004: Competitor Analysis.

This resolves the earlier false duplicate/missing-file interpretation:
- RES-003 is now supplied and is no longer missing.
- The older expanded `duolingo_product_analysis.md` file has no declared document ID and is supplemental, not a second RES-002.
- The earlier Assignment A source-input copy is retained as an archived version; the corrected Assignment A upload is authoritative for ongoing work.
- The corrected Assignment C is byte-identical to the existing repository source input.
- RES-001 remains missing.

## Current repository state
- GitHub repository: everythingmilo/Tinig, default branch main.
- Source register updated to reflect the corrected core set and version handling.
- Added a review of RES-003 and its implications for the MVP.
- The exact corrected Assignment A and Assignment B raw files have now been copied into repository `source_inputs/` and fetched back from GitHub. Both contents match the uploaded source text and their blob SHAs match the supplied upload hashes.
- Product strategy and MVP learning specification remain working defaults, not final claims of validated learning efficacy.
- No production stack selected. A single-file static HTML/CSS/JS proof of concept exists at `prototype/r1/index.html`; it is not a production architecture.
- The R1 prototype uses native Web Audio API from explicit play actions, with generated pulse and rhythm examples, recognition, beat-marker and rhythm-layer construction, feedback, a transfer check, persistent stop/volume controls, and basic progress/focus accessibility support. Script syntax was checked; browser runtime and device compatibility remain untested.
- `prototype/r1/README.md` documents how to open and smoke-test it. `06_QA_REVIEW/R1_PROTOTYPE_TEST_PLAN.md` contains the device matrix and five-person novice protocol.
- `01_RESEARCH/workstreams/primary-source-verification.md` records a partial primary-source verification pass.
- `01_RESEARCH/workstreams/competitor-validation.md` records an official-source competitor review. It corrects the unsupported assumption that no existing product combines gamified music learning, theory, and ear training; Duolingo Music and Perfect Ear both overlap substantially.
- Initial browser audio desk research is documented in `04_TECHNICAL/BROWSER_AUDIO_FEASIBILITY.md`; real-device compatibility remains untested.
- First rhythm lesson R1 (Find the Steady Beat) is specified in `02_PRODUCT/FIRST_RHYTHM_LESSON_SPEC.md` and has a working proof of concept; browser runtime, device, and learner testing remain outstanding.

## Product baseline
- Target learner: self-directed absolute beginner / near-beginner curious about understanding music and listening.
- Scope: music theory + ear training; no instrument-performance instruction in MVP.
- Input: no physical instrument, microphone, or MIDI required; browser audio feasibility remains untested.
- Learning outcome: hear, distinguish, represent, and reconstruct simple rhythmic and tonal patterns, connecting sound to basic notation/terminology.
- Instruction: aural anchor → contrast → guided response → recall/construction → contextual transfer; spaced review across lessons.
- MVP curriculum remains intentionally narrower than RES-003's six-stage long-term curriculum.
- Release: single-user portfolio-grade responsive web product; no accounts or cross-device sync in MVP.

## Next
1. Run the R1 prototype in a browser and resolve any runtime or interaction bugs.
2. Test audio and responsive behavior on physical iOS Safari, Android Chrome, and desktop Chrome; record versions and outcomes.
3. Conduct five-person novice usability sessions using `06_QA_REVIEW/R1_PROTOTYPE_TEST_PLAN.md` and revise the lesson from observed breakdowns.
4. Continue primary-source verification of priority RES-002/003/004 claims and hands-on competitor workflow review; RES-001 remains a non-blocking dependency gap.
5. Finalize production architecture and stack only after audio and interaction feasibility are demonstrated.

## Risks / limitations
- Supplied reports are research inputs, not independently verified evidence.
- RES-001 remains missing.
- RES-002 corrected upload differs from archived repository copy; retain both.
- No direct learner interviews, browser runtime tests, physical-device audio tests, or novice prototype tests have been run.
