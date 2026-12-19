# Tinig — Product Strategy Baseline

**Status:** Delegated product direction for preproduction; reversible pending learner validation.  
**Updated:** 2026-12-19

## Product thesis
Tinig helps complete beginners hear, understand, and use the building blocks of music through a guided, interactive web experience connecting listening with music theory.

## Primary learner
Self-directed absolute beginner or near-beginner curious about how music works and developing listening skills without committing to instrument lessons. Secondary learners may benefit, but the first experience is not optimized for formal classroom management or instrument performance.

## Core learning promise
Learners should increasingly hear a simple rhythmic or tonal pattern, distinguish it from a contrast, represent it visually/notationally, recall or reconstruct it, and apply it in a new example. This is a proposed outcome model, not a measured learning-gain claim.

## MVP scope defaults
### In scope
- Guided beginner progression combining music theory and ear training.
- Browser-generated audio; no physical instrument, microphone, or MIDI requirement.
- Virtual/touch-first response interactions.
- Rhythm and tonal-pattern foundations, explanatory feedback, and low-friction review across sessions.
- A bounded rhythm-notation vocabulary (quarter note and paired eighth notes) and a relative pitch map; neither implies full notation fluency.
- Responsive web; initial test matrix iOS Safari, Android Chrome, desktop Chrome.
- Single-user portfolio-grade release; local persistence only if needed.

### Out of scope
- Instrument technique/performance; microphone pitch detection; live singing evaluation; MIDI.
- Standard pitch staff notation, clefs, note names, solfège, scales/key signatures, named intervals, meter/time signatures, harmony.
- Accounts, social, leaderboards, teacher dashboards, community, cross-device sync.
- Advanced harmony, composition suite, full notation editor, comprehensive exam-prep course.
- Perfect-pitch or guaranteed-efficacy claims.

## Instructional approach
Sound/pattern first, then visual representation and terminology. Working loop: **Listen → Notice → Compare → Respond → Name/Represent → Construct → Transfer → Review**. Use focused practice, then mix prior concepts into later tasks and low-friction reviews. This remains a design hypothesis to validate.

## Curriculum status and next gate
The canonical working architecture is a 13-lesson braided course across rhythm and relative-pitch foundations. See `CURRICULUM_ARCHITECTURE.md` and `MVP_CURRICULUM_MAP.md`. The recommended path is R1–R3, P1–P3, R4–R5, P4–P5, R6, M1, and optional M2. R7 (expanded rhythm symbols) and P6 (clef-less staff) are deferred. This is a course design hypothesis, not learner-validated content.

R1 “Find the Steady Beat” is specified and prototyped. The existing HTML remains a proof of concept; its answer leakage, retry logic, construction validity, and audio cues must be revised before novice testing.

## Competitive context and positioning hypothesis
Duolingo Music and Perfect Ear already combine multiple elements in Tinig's broad intended scope. Tenuto, musictheory.net, and Teoria provide substantial theory/ear-training exercises; Simply Piano and Yousician are more instrument-led. Tinig must not claim to be the first/only theory + ear-training or instrument-free product. Its narrower sound-first, concept-by-concept beginner path is a hypothesis to test, not a proven market gap. See competitor-validation workstream.

## Product experience principles
- Guided, not overwhelming; playful, not childish; original Tinig identity.
- Audio is essential; mistakes teach through useful comparisons and explanations.
- Progress reflects lesson completion and varied evidence, not grinding or a statistical score unsupported by data.
- Resume-friendly and accessible; do not rely on colour alone.
- Learners can continue in one strand if the other is difficult; the integrated capstone is optional.

## Success criteria
Novices should complete the initial learning path and demonstrate improvement on defined rhythm and tonal recognition/construction/transfer tasks. Thresholds and sample size must be specified before testing; current five-person targets are formative only.

## Risks and unknowns
Primary learner needs direct interviews; sound-first sequence and lesson mechanics need novice testing; device/browser audio and accessibility need validation; pitch-map terminology and the sufficiency of rhythm-only notation remain open; learning efficacy is unknown.

## Next step
Complete PRE-015: revise R1 and prepare physical-device and five-person novice validation. Finalize design and technical architecture after the learning path and interaction requirements are stable.
