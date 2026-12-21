# Tinig — MVP Curriculum Map and Lesson Cards

**Status:** Canonical working map, aligned to `CURRICULUM_ARCHITECTURE.md`  
**Updated:** 2026-12-19  
**Scope:** 13 core lessons; R7 and P6 are deferred extensions.

## Course map

| Unit | Sequence | Lesson | Primary skill | Observable exit evidence |
|---|---:|---|---|---|
| U1 Beat and Sound | 1 | R1 — Find the Steady Beat | Beat vs rhythm | Distinguishes the steady beat from the rhythm layer and represents the pulse. |
| U1 Beat and Sound | 2 | R2 — Sound Duration | One-beat vs two-beat sound | Identifies and builds sounds lasting one or two beats against a steady beat. |
| U1 Beat and Sound | 3 | R3 — Silent Beats | Held sound vs silent beat | Identifies a silent beat and marks it distinctly from a held sound. |
| U2 Pitch and Shape | 4 | P1 — High and Low | Relative pitch height | Compares two pitches and orders a small set by height. |
| U2 Pitch and Shape | 5 | P2 — Up, Down, Same | Pitch direction | Tracks each movement in a short sequence. |
| U2 Pitch and Shape | 6 | P3 — Melody Shapes | Contour | Recognises and reconstructs a short melodic contour. |
| U3 Rhythm Patterns | 7 | R4 — Two Sounds, One Beat | Subdivision into two even parts | Distinguishes one sound per beat from two even sounds sharing a beat. |
| U3 Rhythm Patterns | 8 | R5 — Rebuild a Rhythm | Rhythm construction | Reconstructs a short pattern from heard duration, silence, and subdivision blocks. |
| U4 Pitch Movement | 9 | P4 — Adjacent Moves and Skips | Relative movement size | Distinguishes movement to a neighbouring map position from a skip. |
| U4 Pitch Movement | 10 | P5 — Read the Pitch Map | Pitch-map representation | Builds a short heard melody on a relative pitch map and matches map to audio. |
| U5 Reading and Combining | 11 | R6 — Beat Symbols | Basic rhythm notation | Matches heard one-beat and split-beat patterns to quarter and paired-eighth notation. |
| U5 Reading and Combining | 12 | M1 — Rhythm or Melody? | Layer attention | Identifies whether rhythm, pitch, or both changed between two short tunes. |
| U5 Reading and Combining | 13 | M2 — Rebuild the Tune (optional capstone) | Integrated reconstruction | Rebuilds rhythm and pitch separately, then combines them in a new tune. |

## Prerequisite graph

```mermaid
flowchart TD
  R1 --> R2 --> R3
  R1 --> R4 --> R5
  R2 --> R5
  R3 --> R5
  P1 --> P2 --> P3 --> P4 --> P5
  P3 --> P5
  R4 --> R6
  R5 --> R6
  R5 --> M1
  P5 --> M1
  M1 --> M2
```

- R1 and P1 are independent entry lessons.
- Solid arrows are hard prerequisites for the named lesson.
- R2 is a soft support for R4; the learner already has a beat frame from R1.
- R3 is a hard prerequisite for R5 because the rebuild task includes silence.
- R6 depends on hearing and constructing the patterns it represents.
- M1 requires both R5 and P5. M2 follows M1.
- Unlocks are latched. A missed item never relocks an opened lesson.

## Reusable lesson card

Each authored lesson must state:
1. Skill ID and one primary listening distinction.
2. Hard/soft prerequisites.
3. Observable objective and success evidence.
4. Audio target and controlled variables (tempo, register, timbre, loudness).
5. Representation and why it is introduced here.
6. Exercise pattern(s): recognition, discrimination, construction, transfer.
7. Likely misconceptions and distractor rationale.
8. Feedback/remediation device.
9. Accessibility/input requirements.
10. What later lesson reuses the skill.

A lesson is not required to use a separate screen for every instructional phase.

## Detailed lesson cards

### R1 — Find the Steady Beat

- **Skill:** SK-BEAT
- **Prerequisite:** none.
- **Objective:** Distinguish a steady beat from the rhythm played over it, then represent the steady pulse on a simple horizontal grid.
- **Listening target:** The beat maintains even spacing while the rhythm layer varies; rhythm sounds may occur on beats or between them.
- **Representation:** Four-cell beat row, introduced after initial listening/contrast. The visual must not reveal the answer before listening.
- **Exercise patterns:** Hear pulse alone and pulse plus rhythm; same/different; identify the steady layer; build a pulse row; transfer to a new timbre and tempo.
- **Misconceptions:** Beat equals every sound; beat equals the loudest sound; rhythm sounds only occur between beats; beat changes when the rhythm gets busier.
- **Feedback/remediation:** Play pulse alone, then rhythm alone, then combine; point to the invariant spacing.
- **Evidence:** At least one discrimination response and one genuine build/transfer response. The build must be capable of being wrong and checked against the audio.
- **Audio constraints:** No beat-one accent; equalised pulse/layer loudness; vary which rhythm events land on beats; avoid fixed onset order, event count, register, or timbre cues.
- **Status:** Existing prototype is a proof of concept only and must be revised before learner validation (see `FIRST_RHYTHM_LESSON_SPEC.md`).

### R2 — Sound Duration

- **Skill:** SK-DUR
- **Prerequisite:** R1.
- **Objective:** Identify and represent a sound that lasts one beat versus two beats while the underlying beat remains steady.
- **Listening target:** Duration is measured against the beat, not by loudness, pitch, or tempo.
- **Representation:** A length bar spanning one or two beat cells.
- **Exercise patterns:** Compare one-/two-beat sounds; choose which lasts longer; place a duration bar on a one- or two-cell grid; build a four-beat sequence.
- **Misconceptions:** Longer means louder/lower; two-beat sound means slower tempo; count sound onsets instead of beat spans.
- **Feedback/remediation:** Replay over a quiet beat reference; animate the span only while audio plays; say “this sound lasts for two beats.”
- **Evidence:** Correctly classify both durations and build at least one sequence with a two-beat sound.
- **Audio constraints:** Sustaining timbre with controlled envelope; keep the beat audible; avoid silence in this lesson so held and silent are not conflated.

### R3 — Silent Beats

- **Skill:** SK-SIL
- **Prerequisite:** R2.
- **Objective:** Distinguish a silent beat from a sound that continues across a beat, and mark the silent beat on the grid.
- **Listening target:** The beat continues even when no new sound begins.
- **Representation:** Empty dashed-outline beat cell; do not use a hollow notehead-like circle.
- **Exercise patterns:** Hear a pattern and locate the silent beat; compare held vs silent; mark a rest position; transfer to a pattern with the pulse layer muted.
- **Misconceptions:** Silence means the beat stopped; a held sound is the same as a rest; every beat needs an onset.
- **Feedback/remediation:** Replay the beat reference, isolate the held sound, then replay with the silent beat highlighted.
- **Evidence:** Correctly identifies silence and distinguishes it from a held sound.
- **Audio constraints:** Avoid relying on a visible empty cell before the learner listens; use a sustaining timbre for the held-vs-silent contrast.

### P1 — High and Low

- **Skill:** SK-PHT
- **Prerequisite:** none; available from the start.
- **Objective:** Compare two pitches by relative height and order a small set from lower to higher.
- **Listening target:** Pitch height, independent of loudness and duration.
- **Representation:** Two spatial positions or a simple vertical response control; no keyboard or note labels.
- **Exercise patterns:** Hear two tones and choose higher/lower; order three tones; compare with loudness varied independently.
- **Misconceptions:** High means loud; high means short/fast; low means quiet; screen position alone determines the answer.
- **Feedback/remediation:** Replay the pair at matched loudness; use vertical placement as a response scaffold, not as a substitute for hearing.
- **Evidence:** Correctly compares new pairs with loudness and duration varied.
- **Audio constraints:** Start with clearly separated pitches and one consistent timbre; vary register/timbre only in later transfer items.

### P2 — Up, Down, Same

- **Skill:** SK-DIR
- **Prerequisite:** P1.
- **Objective:** Track each movement in a short 3–4-note sequence as up, down, or same.
- **Listening target:** Direction between consecutive notes, not just first-vs-last height.
- **Representation:** Dots on a vertical axis with time moving left to right.
- **Exercise patterns:** Hear and label each move; select the matching path; correct one reversed movement.
- **Misconceptions:** Judge only first and last note; confuse louder with higher; miss a repeated note.
- **Feedback/remediation:** Replay with one note pair highlighted at a time.
- **Evidence:** Identifies a middle movement correctly in a fresh sequence.
- **Audio constraints:** Equal durations and controlled loudness; use repeated pitches for “same”.

### P3 — Melody Shapes

- **Skill:** SK-SHAPE
- **Prerequisite:** P2.
- **Objective:** Recognise and reconstruct the overall contour of a short melody, including a turning point.
- **Listening target:** The sequence of rises, falls, and repeated notes; contour can remain the same when transposed.
- **Representation:** A connected line or simple unlabelled path; introduce the five-position ladder only as needed for later exact placement.
- **Exercise patterns:** Match audio to contour; identify same shape with a different starting pitch; rebuild a contour.
- **Misconceptions:** Different starting note means different shape; judge only first/last note; confuse contour with rhythm.
- **Feedback/remediation:** Replay and highlight one movement at a time; compare the learner's line with the target.
- **Evidence:** Correctly identifies a transposed contour, not only a memorised pitch sequence.
- **Audio constraints:** Equal note durations; vary starting pitch while preserving contour for transfer.

### R4 — Two Sounds, One Beat

- **Skill:** SK-SPLIT
- **Prerequisite:** R1; R2 is helpful but not a hard gate.
- **Objective:** Distinguish one sound per beat from two evenly spaced sounds sharing one beat.
- **Listening target:** Subdivision changes the number of sound onsets inside a beat, not the beat's tempo.
- **Representation:** A beat cell split into two equal positions.
- **Exercise patterns:** Hear one vs two sounds per beat; choose which beat is split; place two sound markers in one beat.
- **Misconceptions:** Two sounds means the tempo doubled; second sound is a new beat; uneven pair is an even split.
- **Feedback/remediation:** Slow replay with the beat highlighted; show the two halves lighting within one beat.
- **Evidence:** Correctly identifies and builds a split beat at normal speed.
- **Audio constraints:** Exact even halves; avoid triplets/swing in MVP.

### R5 — Rebuild a Rhythm

- **Skill:** SK-PATT
- **Prerequisites:** R2, R3, R4.
- **Objective:** Reconstruct a short rhythm from a constrained set of one-beat, two-beat, silent, and split-beat blocks.
- **Listening target:** Hold the pattern's order and beat positions, not merely count the number of sounds.
- **Representation:** Four-beat grid with distinct duration/silence/subdivision blocks.
- **Exercise patterns:** Build from audio; find one differing beat; repair a near-match.
- **Misconceptions:** Count onsets instead of beat spans; confuse held and silent; produce a pattern with too many/few beats.
- **Feedback/remediation:** Play learner version and target; highlight the first differing beat; explain why the grid does not fill the required span.
- **Evidence:** One fresh blank-grid reconstruction and one near-match discrimination.
- **Audio constraints:** Use multiple block types; keep pattern length constrained; do not always place silence in the same position.

### P4 — Adjacent Moves and Skips

- **Skill:** SK-STEP
- **Prerequisite:** P3.
- **Objective:** Distinguish movement to a neighbouring position on the taught pitch map from a move that skips one or more positions.
- **Listening target:** Relative size of movement within the constrained map, independent of loudness or duration.
- **Representation:** Five-position vertical map with adjacent positions and skip distances.
- **Exercise patterns:** Compare movement sizes; classify a short sequence; build a path with one adjacent move and one skip.
- **Misconceptions:** Step means semitone; step means up; leap means high; infer size from loudness.
- **Feedback/remediation:** Count map positions while replaying the pair; use plain-language “next position” and “skip” before introducing “step/leap”.
- **Evidence:** Correctly classifies adjacent vs skip moves in a new sequence.
- **Audio constraints:** Use clearly discriminable gaps first; do not require the learner to hear semitone differences before testing. Treat the semitone/scale-step assumption as a validation question.

### P5 — Read the Pitch Map

- **Skill:** SK-MAP
- **Prerequisites:** P3, P4.
- **Objective:** Place a heard short melody on the relative pitch map and match a displayed map to the correct audio.
- **Listening target:** Exact relative positions and order, not absolute note identity.
- **Representation:** Time runs left to right; vertical position indicates relative pitch; dots show notes; no keyboard, clef, note names, or color-only cues.
- **Exercise patterns:** Hear-to-map construction; map-to-audio matching; identify one note that differs.
- **Misconceptions:** Preserve contour but place wrong rung; reverse the map; confuse horizontal time with pitch; assume the map names absolute notes.
- **Feedback/remediation:** Compare one note at a time and replay the differing pitch pair.
- **Evidence:** Builds one fresh map and recognises a map with a changed internal note.
- **Audio constraints:** Randomise tonic/register within safe audible bounds; equal note durations unless duration is the target.

### R6 — Beat Symbols

- **Skill:** SK-RSYM
- **Prerequisites:** R4, R5.
- **Objective:** Match heard one-beat sounds and two even sounds per beat to quarter-note and paired-eighth-note notation, and read a short written pattern to choose its sound.
- **Listening target:** Symbol-to-duration mapping; notation does not encode loudness or timbre.
- **Representation:** Single-line rhythm notation with a clear beat grouping; teach “one-beat note” and “two sounds sharing one beat” before the formal names.
- **Exercise patterns:** Hear-to-symbol matching; symbol-to-audio matching; build a short written pattern from symbols.
- **Misconceptions:** Quarter means one quarter of a beat; notehead means pitch/loudness; beam means a held sound; spacing alone determines duration.
- **Feedback/remediation:** Align the beat grid beneath the notation; play the learner's selection and target side by side.
- **Evidence:** Correctly reads an unseen simple pattern and matches audio to symbols.
- **Audio constraints:** Keep note values within the taught set; no meter/time-signature vocabulary.

### M1 — Rhythm or Melody?

- **Skill:** SK-LAYER
- **Prerequisites:** R5, P5.
- **Objective:** Compare two short generated tunes and identify whether rhythm, pitch contour, or both changed.
- **Listening target:** Attend to one dimension while the other remains stable.
- **Representation:** A simple tune map combining the already-learned rhythm grid and pitch path; reveal layer solo controls only when needed.
- **Exercise patterns:** Same/different by dimension; isolate rhythm or pitch; repair the changed layer.
- **Misconceptions:** Pitch change masks rhythm change; hear pitch shift as tempo change; infer “both” from any difference.
- **Feedback/remediation:** Play rhythm alone or pitch alone, then replay the combined tune.
- **Evidence:** Correctly detects a rhythm-only change and a pitch-only change in fresh examples.
- **Audio constraints:** Change one dimension at a time in practice; reserve both-changed examples for later checks.

### M2 — Rebuild the Tune (optional capstone)

- **Skill:** SK-TUNE
- **Prerequisite:** M1.
- **Objective:** Reconstruct both the rhythm and pitch path of a new short tune; report each layer's result separately.
- **Listening target:** Both dimensions in a short monophonic pattern.
- **Representation:** Reuse the rhythm grid and pitch map; do not add a new notation system.
- **Exercise patterns:** Build rhythm layer; build pitch layer; combine; compare learner version with target.
- **Misconceptions:** Let one correct layer hide the other; confuse note order and rhythm placement; treat the tune map as absolute pitch notation.
- **Feedback/remediation:** Identify the first differing beat or note and replay only that layer before recombining.
- **Evidence:** Each layer is evaluated separately; capstone completion requires both layers to be reconstructed.
- **Audio constraints:** New tune, altered timbre/tempo/register; generated examples only, no copyrighted melodies.

## Deferred extensions (not core MVP)

| ID | Lesson/module | Why deferred |
|---|---|---|
| R7 | Holds and Rests — half-note and quarter-rest symbols | Core already teaches held duration and silent beats perceptually; add standard symbols only after R6 testing. |
| P6 | Ladder to Staff — clef-less five-line staff | Not conventional pitch notation; defer until clef and note-name mapping can be taught coherently. |
| E1 | Meter and beat grouping | Requires beat-pattern foundations and introduces a separate grouping concept. |
| E2 | Richer rhythm values, ties, dots, triplets, syncopation | Beyond the core four rhythm blocks and two subdivision positions. |
| E3 | Home tone, scale, movable-do/scale-degree language | Requires a tonal-centre framework and a learner-tested naming choice. |
| E4 | Named intervals | Needs a scale/key frame and more pitch material. |
| E5 | Clefs, letter names, accidentals, conventional staff reading | Defer as a coherent pitch-notation module, not a partial clef-less preview. |
| E6 | Harmony, triads, progressions | Outside foundational rhythm/relative pitch goals. |
| E7 | Longer dictation/composition | Requires more expressive input and longer patterns. |
| E8 | Timing-graded tapping | Requires physical-device latency testing and a separate accessibility decision. |
