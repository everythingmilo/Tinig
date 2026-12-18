# Tinig — MVP Learning Experience Specification

**Status:** Delegated working specification. The curriculum below is an MVP outline, not a fully authored or validated course.  
**Updated:** 2026-12-18  
**Depends on:** RS-01, RS-03, RS-05, PRODUCT_STRATEGY_DRAFT.md

## 1. MVP learning promise
A complete beginner can hear a short musical pattern, identify a meaningful difference, connect it to a simple visual/notational representation, and reconstruct or apply it in a new example. The MVP demonstrates a coherent learning loop across rhythm and pitch/tonal foundations; it is not a complete music theory course.

## 2. Learner starting point
Assume the learner cannot read standard notation and does not know note names, intervals, scales, or time signatures. They can listen and tap/select, but have no physical instrument, microphone, or MIDI device. Do not assume a particular age, musical culture, genre, or language.

## 3. Current curriculum outline — provisional
This is the existing topic sequence, not the final prerequisite-aware course map. PRE-014 may revise its order, grouping, pacing, or dependencies.

### Strand A — Rhythm
- **A1 Beat vs. rhythm:** distinguish a regular underlying beat from the rhythm played over it.
- **A2 Long and short sounds:** hear and compare contrasting durations.
- **A3 Subdivision:** hear one beat divided into two even parts.
- **A4 Simple rhythm notation:** connect heard patterns to a small notation vocabulary, initially quarter-note and paired eighth-note values; rests only if clearly teachable.
- **A5 Transfer:** identify and represent a novel rhythm using the concepts above.

### Strand B — Pitch / tonal pattern
- **B1 High and low:** compare and order pitches by relative height.
- **B2 Melodic direction:** identify short patterns that move up, down, or repeat.
- **B3 Step and leap:** distinguish small from larger pitch movement using controlled examples.
- **B4 Pitch pattern to visual representation:** connect heard patterns to a vertical pitch map or constrained staff; defer full note naming and key signatures.
- **B5 Transfer:** identify relative movement in a novel pattern.

### Capstone
A mixed challenge combining simple rhythm and short tonal contour. Learner listens, identifies the target, and constructs a representation; feedback explains which dimension differs.

## 4. Required curriculum architecture deliverable
Before full application implementation, specify:
- Course/unit map and explicit MVP boundary.
- Prerequisites and dependency rationale for each concept.
- Observable lesson-level learning objectives.
- Lesson sequence and pacing/cognitive-load hypotheses with rationale.
- Reusable lesson blueprint based on sound-first learning, contrast, guided practice, retrieval/construction, feedback, and transfer.
- Exercise families, example-generation constraints, distractor logic, and feedback patterns.
- Assessment evidence for recognition, discrimination, construction, recall, and transfer.
- Explicit mastery/progression rules, retry behavior, and remediation.
- Spaced/interleaved review model that does not become punitive or obscure learning evidence.
- Fully specified representative lessons beyond R1, including rhythm and pitch.
- Open pedagogical decisions (relative pitch representation, solfege/note naming, staff introduction) with recommended defaults and evidence limits.
- Longer-term curriculum direction clearly separated from first-release scope.

## 5. Reusable lesson interaction logic
Context/audio anchor → attention cue → discrimination → response → explanatory feedback → representation → retrieval → transfer → later review. Not every lesson needs nine separate screens; preserve the instructional logic while keeping friction low.

## 6. Interaction and accessibility
- Play/replay/pause/stop and visible playing state; never autoplay before user gesture.
- Short, consistent-loudness examples; no startling sounds.
- Visual representations and labels; do not rely on color alone.
- Clear non-audio instructions and controls; disclose when listening is essential.
- Large touch targets; mouse/keyboard support.
- Avoid timing-sensitive grading initially.
- Do not penalize replay; calm retry path; no hearts/energy gate.

## 7. Assessment model
For each concept distinguish recognition, discrimination, construction, recall, and transfer. A correct multiple-choice answer alone is not evidence of transfer.

Formative prototype targets: at least 4/5 novices complete core tasks without facilitator explanation, explain the listening target, and complete the novel transfer item; document exact failures. All should replay and recover from errors. These are usability/comprehension thresholds, not population efficacy evidence.

## 8. MVP exclusions
Full note-name memorization, all clefs, key signatures, scales, chord qualities/progressions, harmonic analysis, sight-reading fluency, extensive dictation, composition tools, instrument technique, microphone pitch detection, singing assessment, MIDI, AI tutor, complex learner model, accounts, social, leaderboards, teacher dashboards, payments, punitive streak/energy systems.

## 9. Validation and implementation gates
Full application implementation waits until R1's key audio interactions are validated on target devices; beginner testing informs revisions; curriculum architecture and representative lesson specs are complete; design/accessibility requirements are reviewed; and technical architecture/stack is selected against actual learning interactions.

## 10. Evidence basis and limits
RES-002/003/004 are research inputs, not independent proof of this exact sequence. RS-01 supports testing retrieval, spacing, and sound/pattern-to-symbol connections, but does not prove the current order is optimal. The curriculum remains a product design hypothesis until reviewed and tested with learners.
