# Tinig — First Rhythm Lesson Specification

**Lesson:** R1 — Find the Steady Beat  
**Status:** Revised instructional specification; current HTML proof of concept does not yet conform  
**Updated:** 2026-12-19  
**Research basis:** RES-002/003 (project inputs), CE-01–CE-06, `MVP_LEARNING_SPEC.md`, PRE-014 R1 code review

## Learning outcome
By the end of this lesson, a complete beginner can distinguish a steady beat from the rhythm played over it, identify the steady beat in a fresh short example, and construct a simple visual representation of the beat/rhythm relationship.

**One concept only:** beat vs rhythm. Do not introduce note names, fractions, meter, staff notation, syncopation, or subdivision in R1.

## Learner assumptions
- No assumed music-reading or theory knowledge.
- Can listen and select/place visual markers.
- Has a phone, tablet, or desktop browser.
- Can replay without penalty.
- Does not need an instrument, microphone, MIDI, or singing.

## Instructional sequence
Adapt the project's five-phase RES-003 lesson structure while keeping representations progressively revealed. Do not show audio, keyboard, and staff notation simultaneously.

### 1. Aural anchor
- Play a short, evenly spaced pulse alone.
- Play the same underlying pulse with a rhythm layer added.
- Do not reveal the answer legend before the first listening/discrimination task.
- Replay remains available.

### 2. Contrastive discovery
- Compare pulse-only and pulse-plus-rhythm examples.
- Ask what remains steady while the sound pattern changes.
- Only after the learner has attempted the distinction, name **beat** (the steady underlying pulse) and **rhythm** (the pattern of sound durations/onsets over time).
- Avoid wording that implies rhythm sounds only occur between beats or that every beat must contain a new onset.

### 3. Guided recognition and discrimination
Use several short prompts, not repeated attempts at one fixed multiple-choice item:
- Identify the steady layer in a new pulse-plus-rhythm example.
- Compare two examples and decide whether the beat stayed the same.
- Identify the pulse when the rhythm layer is louder or denser.
- Keep response controls unavailable until required audio has played fully once.
- Use a Check/Confirm action; after a miss, explain and provide a fresh parallel item.

### 4. Construction
- Provide a four-beat row and let the learner construct the steady beat representation from audio.
- Construction must be genuinely answerable incorrectly and checked against a target.
- Add or select a rhythm layer whose events sometimes coincide with beat onsets and sometimes occur between them.
- Do not grade tap timing; the interaction is positional, not latency-sensitive.

### 5. Fresh-example check
- Use a new timbre and a meaningfully different tempo within a comfortable range.
- Change the rhythm layer's density and its relationship to beat onsets.
- Ask the learner to identify the steady beat and construct or repair the representation.
- A changed oscillator frequency alone is not a meaningful transfer manipulation.

## Audio and item-generation constraints
- No beat-one accent; no implied meter or “special first beat”.
- Equalise pulse and rhythm-layer loudness; sometimes make the rhythm layer louder.
- Vary onset order and event count so neither reveals the answer.
- Rhythm sounds may occur on beats and between beats; include irregular patterns as appropriate to the target.
- Use consistent, comfortable timbres; no startling transients.
- Keep examples long enough to establish the pattern; duration remains a test variable.
- No autoplay. Start/resume only from an explicit user gesture.
- Visible playing state; persistent Stop and volume controls.
- Audio failure produces an inline, recoverable error and retry; never a blocking alert.
- Replay is always free.

## Assessment evidence
Capture separately:
- **Recognition:** identifies the beat in a played example.
- **Discrimination:** distinguishes pulse-only from pulse-plus-rhythm or detects a beat change.
- **Construction:** builds a beat row and rhythm layer that can be wrong and checked.
- **Fresh-example transfer:** succeeds when irrelevant surface features (such as timbre/tempo) change.

Do not treat one multiple-choice answer, repeated guessing, or an ungradable tap task as mastery.

## Prototype acceptance criteria
These are formative targets, not research norms:
- No answer wording or visual cue reveals the correct answer without listening.
- Audio-dependent controls unlock only after full playback.
- Wrong first responses receive explanatory feedback and a fresh parallel item.
- Answer positions are varied; same/different items are balanced.
- Construction can fail and is scored against the audio target.
- No beat-one accent or fixed loudness/register/event-count cue identifies the pulse.
- Beat and rhythm layers vary in onset relation; not every rhythm event sits between beats.
- Visible playing state, Stop, volume, inline audio error/retry, focus visibility, reduced-motion handling, keyboard operation, and usable touch targets are present.
- On target devices, playback starts only after a user gesture and recovers after interruption.
- At least 4/5 novice participants complete each core interaction without facilitator explanation, explain what remains steady in their own words, and complete the fresh-example check; document exact breakdowns and revise rather than treating the threshold as efficacy proof.

## Out of scope
Quarter/eighth/half note symbols, rests notation, meter/time signatures, tempo changes as a vocabulary lesson, swing, timing-graded tapping, full rhythm editor, accounts, analytics, leaderboards, streaks, or progression economy.

## Open observations
1. Do learners hear the beat as an underlying regularity before the term is introduced?
2. Does the beat row clarify the sound or cue the answer?
3. Do learners understand that rhythm events can occur on or between beats?
4. Does the construction task test listening rather than visual pattern matching?
5. Are examples long and comfortable enough on phone speakers and headphones?

## Evidence boundary
The lesson sequence adapts RES-003's aural anchor, contrastive discovery, guided recognition, recall/construction, and contextual capstone. CE-01 supports sound-to-symbol connection as a defensible approach, not a universal law. Exact screen count, duration, sound design, and task difficulty remain hypotheses. The current `prototype/r1/index.html` has not been updated by this spec and must not be described as conforming until revised and tested.
