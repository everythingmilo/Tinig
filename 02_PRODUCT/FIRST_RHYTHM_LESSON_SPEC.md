# Tinig — First Rhythm Lesson Specification

**Lesson:** R1 — Find the Steady Beat  
**Status:** Prototype-ready instructional draft; learner validation pending  
**Updated:** 2026-12-18  
**Research basis:** RES-002, RES-003, MVP_LEARNING_SPEC.md

## Learning outcome

By the end of this lesson, a complete beginner can distinguish a steady beat from the changing rhythm played over it, identify the steady pulse in a short example, and construct a simple visual representation of a rhythm against a pulse.

**One concept only:** beat vs. rhythm. Do not introduce note names, fractions, time signatures, meter labels, staff notation, or syncopation in this lesson.

## Learner assumptions

- Has no assumed music-reading knowledge.
- Can listen and tap/select.
- Has access to a phone, tablet, or desktop browser.
- Can replay examples without penalty.
- Does not need an instrument, microphone, or MIDI.

## Instructional design

Adapt RES-003's five phases while keeping representations progressively revealed. Do not show audio, keyboard, and staff notation simultaneously; the first lesson uses audio plus a simple horizontal pulse/rhythm visual only.

### 1. Hook & aural anchor

**Prompt:** "Listen. Can you hear the steady pulse underneath the sounds?"

- Play a short soft percussion pulse alone.
- Then play the same pulse with a contrasting rhythm layered over it.
- No formal definition at the start.
- Learner can replay both examples.

### 2. Contrastive discovery

Play two short examples:
- Example A: evenly spaced pulse only.
- Example B: the same underlying pulse plus a changing rhythm.

Ask: "Which part stays steady?"

Reveal a simple visual distinction:
- **Beat:** evenly spaced markers.
- **Rhythm:** the pattern of sounds moving around/over those markers.

Keep the terms short and concrete. Avoid implying that every musical rhythm must change on every beat.

### 3. Guided recognition

Use 3–4 prompts, with examples changing but the underlying concept held constant:
1. Hear a pulse alone; choose the evenly spaced visual row.
2. Hear pulse plus rhythm; select which row shows the steady beat.
3. Hear two patterns; identify which one keeps the same pulse.
4. Replay a pattern and tap/select the beat markers (no speed grading).

Feedback should explain the feature, not merely mark right/wrong. On an error, replay the relevant audio and point out the evenly spaced pulse.

### 4. Recall & construction

Show four empty beat positions on a horizontal timeline. The learner places evenly spaced beat markers, then chooses a simple rhythm overlay from two or three options.

The task assesses whether the learner can separate the steady underlying pulse from the changing sound pattern. It does not grade tap timing.

### 5. Contextual capstone

Play a new short percussion example that was not used in instruction. Ask the learner to identify the steady beat and construct a matching simple visual pattern. Change the surface sound/pattern while keeping the target concept the same.

## Audio behavior

- No autoplay.
- First Play action initializes/resumes audio from the user gesture.
- Play, replay, and stop controls remain visible.
- Show an unmistakable playing state.
- Use short, soft percussive sounds with controlled loudness.
- Avoid simultaneous dense layers.
- If playback fails, show a retry path and a plain-language explanation.
- Audio implementation follows 04_TECHNICAL/BROWSER_AUDIO_FEASIBILITY.md.

## Prototype assessment

Capture evidence separately for:
- **Recognition:** identifies the steady beat.
- **Discrimination:** distinguishes pulse-only from pulse-plus-rhythm.
- **Construction:** places a regular beat pattern and separates the rhythm overlay.
- **Recall:** completes a task without the answer visualized.
- **Transfer:** succeeds on a novel example.

Do not treat a single multiple-choice item as mastery.

## Prototype acceptance criteria

These are formative usability targets, not research norms:
- At least 4/5 novice participants complete each core interaction without facilitator explanation.
- At least 4/5 can explain in their own words what stays steady.
- At least 4/5 correctly complete the novel transfer item, or the exact misunderstanding is documented and the lesson revised.
- All participants can replay audio and recover from an error without assistance.
- No critical playback, touch-target, or responsive-layout failure on tested devices.

## Out of scope

- Quarter/eighth/half note names or notation.
- Meter/time signatures.
- Tempo changes or swing.
- Tap-latency scoring.
- Full rhythm editor.
- Accounts, analytics, leaderboards, streaks, or progression economy.

## Open design questions for prototype observation

1. Does the learner understand "steady beat" before the term "rhythm" is introduced?
2. Does the visual pulse row help, or does it distract from listening?
3. Is tapping an optional support or a confusing requirement?
4. Does the learner distinguish the beat from the rhythm without relying on the same audio examples?

## Evidence boundary

RES-003 recommends an aural hook, contrastive discovery, guided recognition, recall/construction, and contextual capstone. This specification applies that sequence to one narrow concept. Exact screen count, lesson duration, sound design, and task difficulty remain hypotheses to test.
