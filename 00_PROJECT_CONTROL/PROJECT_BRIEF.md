# Project Brief — Tinig

**Status:** Preproduction working brief; curriculum architecture is reconciled as a delegated default and remains subject to learner validation.

## Opportunity
Music theory can feel abstract, terminology-heavy, and disconnected from hearing or making music. Tinig investigates a guided web experience connecting accessible learning with meaningful theory and ear-training capability.

## Audience
Primary working hypothesis: self-directed absolute beginner / near-beginner who wants to understand music and develop listening skills without first committing to instrument lessons. Validate through direct learner research.

## Intended outcome
A responsive web application teaching music theory and ear training through a structured, interactive learning journey.

## Known direction
- Playful, guided, game-like progression.
- Original identity/assets; Duolingo is an interaction reference, not a branding template.
- Touch-first responsive web.
- Browser-generated audio and virtual response controls; no physical instrument, microphone, or MIDI required by delegated MVP default.
- Portfolio-grade quality.

## Curriculum status
The canonical working MVP is a 13-lesson braided sequence across rhythm and relative-pitch foundations:
- Rhythm: beat vs. rhythm; one-/two-beat duration; silent beats; two-even-sounds subdivision; short rhythm reconstruction; quarter and paired-eighth symbols.
- Pitch: high/low; up/down/same; contour; adjacent move vs. skip; relative pitch-map reading/construction.
- Integration: rhythm-vs-melody attention and an optional integrated capstone.

See `02_PRODUCT/CURRICULUM_ARCHITECTURE.md` and `02_PRODUCT/MVP_CURRICULUM_MAP.md`. R7 (expanded rhythm symbols) and P6 (clef-less staff) are deferred. This is a design hypothesis, not a learner-validated course.

## Scope boundaries
- MVP teaches theory + ear training, not instrument technique/performance.
- No physical instrument, microphone, or MIDI dependency.
- No standard pitch staff, clefs, note names, solfège, meter/time signatures, harmony, or timing-graded tapping in the MVP.
- No copied proprietary brand assets, characters, UI, or protected content.
- No accounts, social, teacher dashboard, leaderboard, or cross-device sync in first portfolio release.

## Current prototype evidence
The owner reports R1 works well in their browser. This is an owner smoke test only; it does not establish compatibility across the target device matrix or learning effectiveness with beginners. Code review found assessment and audio-cue issues; the current HTML remains a proof of concept pending revision.

## Remaining preproduction work
- Revise R1 against `FIRST_RHYTHM_LESSON_SPEC.md`.
- Validate audio on target physical devices and test revised R1 with five novice learners.
- Validate representative R2 and P1 lessons and the braided course experience.
- Finalize design/accessibility and technical architecture based on validated learning interactions.
