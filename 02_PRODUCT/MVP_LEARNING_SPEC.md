# Tinig — MVP Learning Experience Specification

**Status:** Delegated working specification; validate with novice learners and browser prototypes before implementation.  
**Updated:** 2026-12-18  
**Depends on:** RS-01, RS-03, PRODUCT_STRATEGY_DRAFT.md

## 1. MVP learning promise

A complete beginner can hear a short musical pattern, identify a meaningful difference, connect the pattern to a simple visual/notational representation, and reconstruct or apply it in a new example.

The MVP demonstrates a coherent learning loop across **rhythm** and **pitch/tonal pattern** foundations. It is not a complete music theory course.

## 2. Learner starting point

Assume the learner:
- Cannot read standard music notation.
- Does not know note names, intervals, scales, or time signatures.
- Can listen to audio and tap/select on a screen.
- Has no physical instrument, microphone, or MIDI device available.
- May be using a phone with sound on, but must be able to control replay and volume.

Do not assume a particular age, prior musical culture, preferred genre, or language background.

## 3. Curriculum slice

### Strand A — Rhythm: hear and represent a pulse pattern

**A1. Beat vs. rhythm**
- Hear a steady pulse and a short rhythm phrase.
- Distinguish the regular beat from the changing pattern played over it.
- Response: tap along / select which layer stays steady.

**A2. Long and short sounds**
- Compare simple duration patterns.
- Hear and identify a pattern with contrasting long/short events.
- Response: choose or arrange duration blocks.

**A3. Subdivision**
- Hear one beat divided into two even parts.
- Compare beat-level and subdivided patterns.
- Response: tap or arrange the subdivisions against a visual pulse.

**A4. Simple rhythm notation**
- Connect the previously heard long/short patterns to a small, consistent notation vocabulary (initially quarter-note and paired eighth-note values; rests only if the prototype can explain them clearly).
- Response: match heard pattern to notation and build a short pattern from notation.

**A5. Transfer check**
- Hear a new rhythm pattern with the same underlying concepts and represent it without a worked example.

### Strand B — Pitch: hear and represent a tonal pattern

**B1. High and low**
- Compare pitches and order them by relative height.
- Response: choose the higher/lower sound; arrange a small set.

**B2. Melodic direction**
- Hear short three- or four-note patterns that move up, down, or repeat.
- Response: select or draw the contour.

**B3. Step and leap**
- Compare patterns with small versus larger pitch movement, using carefully controlled examples.
- Response: discriminate and reconstruct a short pattern from relative movement.

**B4. Pitch pattern to visual representation**
- Connect heard patterns to a simple vertical pitch map or a deliberately constrained staff example.
- Do not introduce full note naming, key signatures, or complex clef reading in this first slice.
- Response: match audio to visual pattern, then construct a new pattern.

**B5. Transfer check**
- Hear a new short pattern and identify its direction/relative movement without relying on the exact examples used in instruction.

### Capstone — Hear, compare, build
A mixed mini-challenge combining a simple rhythm and a short tonal contour. The learner must listen, identify the target, and construct a representation. Feedback explains the dimension that differs.

## 4. Lesson interaction loop

1. **Context:** play a short musical example before introducing dense terminology.
2. **Attention cue:** direct attention to one feature (pulse, duration, pitch height, direction).
3. **Discrimination:** compare two examples or identify a contrast.
4. **Response:** tap, select, arrange, or build using touch-first controls.
5. **Feedback:** replay target and response; explain the audible/visual difference.
6. **Representation:** connect the sound to a simple visual or notation.
7. **Retrieval:** ask the learner to recall or build without showing the answer.
8. **Transfer:** change the notes/rhythm while preserving the concept.
9. **Review:** revisit previously learned concepts in later sessions.

Not every lesson needs all nine steps as separate screens. Preserve the instructional logic while keeping interaction friction low.

## 5. Interaction and accessibility requirements

- Audio controls: play, replay, pause/stop, and a visible indication when audio is playing.
- Never autoplay sound before a user gesture.
- Keep examples short and consistent in loudness; avoid startling sounds.
- Provide visual representations and labels; do not rely on color alone.
- Provide non-audio equivalents for instructions and controls. If the task inherently tests listening, clearly state that sound is required.
- Make answer targets large enough for touch.
- Support mouse and keyboard for desktop use.
- Avoid timing-sensitive grading in the first prototype; assess pattern correctness before measuring tap latency.
- Give learners control over replay. Do not penalize repeated listening.
- Provide a calm retry path; no hearts/energy gate on learning attempts.

## 6. Assessment model

### Learning evidence to collect
For each concept, distinguish:
- **Recognition:** identify a heard pattern or feature.
- **Discrimination:** distinguish between two similar patterns.
- **Construction:** create a matching visual/notational pattern.
- **Recall:** respond without a visible worked answer.
- **Transfer:** apply the same concept to a new pattern.

A correct multiple-choice response alone is not sufficient evidence of transfer.

### Prototype acceptance criteria
These are product test thresholds, not scientific norms:
- At least 4 of 5 novice test participants can complete each core task without the facilitator explaining the interaction.
- At least 4 of 5 can correctly explain in their own words what feature they were listening for after the lesson.
- In a short post-check, each participant achieves at least 80% accuracy across a small, pre-defined set of novel rhythm and pitch-pattern items, or the test records exactly which concepts fail.
- Participants can replay audio and recover from mistakes without assistance.
- No critical audio playback, touch target, or layout failure on the initial target device matrix.

Do not interpret a 5-person prototype as evidence of population-level learning efficacy. It is formative usability and task-comprehension testing.

## 7. MVP exclusions

- Full note-name memorization, all clefs, key signatures, scales, chord qualities, chord progressions, harmonic analysis.
- Sight-reading fluency, melodic dictation at scale, composition tools, instrument technique, microphone pitch detection, singing assessment, MIDI.
- Adaptive AI tutor or complex learner model.
- Accounts, social/community features, public leaderboards, teacher dashboards, payments, analytics beyond what is needed for local testing.
- Streak pressure, energy systems, XP farming, competitive ranking.

## 8. Product risks to test

| Risk | How to test | Fallback |
|---|---|---|
| Browser audio is unreliable on mobile | Test playback and interaction on iOS Safari and Android Chrome | Simplify audio scheduling; reduce simultaneous sounds; provide explicit start/replay |
| Sound-first feels too abstract without a physical instrument | Test the virtual response controls and visual mappings | Add a simple on-screen keyboard only if it improves comprehension |
| Notation appears too early | Observe learner explanations and errors | Delay notation until sound distinctions are understood |
| Multiple choice creates false confidence | Include construction and transfer items | Increase build/recall checks |
| Lesson path feels childish or overly gamified | Test tone and motivation with target learners | Use restrained progress feedback and mature visual language |

## 9. Exit gate before implementation

Do not begin full product implementation until:
1. Browser audio feasibility has been tested on target devices.
2. A clickable or coded prototype has been tested with at least five true beginners.
3. The exact first lesson and assessment items are specified.
4. Accessibility and reduced-motion/audio-control behavior are reviewed.
5. The implementation stack is selected based on the prototype's actual interaction and audio requirements.

## 10. Evidence basis and limits

- RS-01 supports testing spacing, retrieval, and sound/pattern-to-symbol connections; it does not prove this exact sequence is optimal.
- RS-03 supports a guided novice experience as a reasonable hypothesis; direct learner interviews remain outstanding.
- The curriculum slice is a product scope decision, not an externally validated universal curriculum.
