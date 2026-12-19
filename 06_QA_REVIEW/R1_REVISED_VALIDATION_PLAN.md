# R1 — Revised Prototype Validation Plan

**Status:** Ready after the R1 prototype is revised; no revised build or participant/device tests are complete.  
**Updated:** 2026-12-19  
**Authority:** `02_PRODUCT/FIRST_RHYTHM_LESSON_SPEC.md`

## 1. Purpose and boundaries

Validate whether revised R1 communicates and measures the distinction between a steady beat and the rhythm played over it. This is formative usability/comprehension testing, not a learning-efficacy study.

Do not treat the current `prototype/r1/index.html` as conforming. PRE-014 code inspection found answer leaks, fixed answer positions, repeat-until-correct on the same items, a non-failable construction task, weak transfer, unintended loudness/register/accent/onset cues, and no clear playing state.

## 2. Prototype acceptance gate — before participants

| ID | Requirement | Pass condition |
|---|---|---|
| R1-01 | No autoplay | No sound on load, route entry, or feedback. Audio starts only after an explicit user gesture. |
| R1-02 | Full-playback gate | Audio-dependent response controls unlock only after the required example has played fully once. |
| R1-03 | No answer leaks | Prompt wording, option labels, lengths, colours, positions, event counts, and visual weights do not reveal the answer without listening. |
| R1-04 | First confirmed answer | A Check/Confirm action distinguishes considered answers from accidental taps. |
| R1-05 | Fresh retry | A wrong first response receives explanatory feedback and a fresh parallel item; the same item is not repeatedly guessable. |
| R1-06 | Real construction | Learner builds a beat row and rhythm layer that can be wrong; the result is checked against the generated target. No timing grading. |
| R1-07 | Audio cue control | No beat-one accent; pulse and rhythm-layer loudness are equalised; rhythm layer sometimes lands on beat onsets and sometimes between; vary event count/onset order. |
| R1-08 | Transfer | New example changes at least timbre and tempo, and changes rhythm density/onset relation; a changed oscillator frequency alone is insufficient. |
| R1-09 | Playback state | Clear playing/finished/stopped/unavailable state; Stop and volume remain available. |
| R1-10 | Error recovery | Audio failure appears inline with a retry action; no blocking alert. Failed audio items are voided. |
| R1-11 | Accessibility | Keyboard, mouse, and touch work; focus is visible and managed; reduced motion supported; state never depends on colour alone. |
| R1-12 | Responsive layout | No horizontal overflow at narrow phone widths; targets remain usable. |
| R1-13 | Audio comfort | Short, soft, consistent-level sounds; no startling transients. |

A static source review and script syntax check are necessary but do not count as browser/device validation.

## 3. Physical-device smoke test

Test the same build on each target:

| Device | Browser | OS/browser version | First Play | Replay | Stop/volume | Background/return | Layout/touch | Notes |
|---|---|---|---|---|---|---|---|---|
| iPhone or iPad | Safari | Record | Pending | Pending | Pending | Pending | Pending | |
| Android phone/tablet | Chrome | Record | Pending | Pending | Pending | Pending | Pending | |
| Desktop/laptop | Chrome | Record | Pending | Pending | Pending | Pending | Pending | |

For each device:
1. Load page; confirm silence until Play.
2. Play, replay, and stop pulse-only and pulse-plus-rhythm examples.
3. Change volume before and during playback.
4. Background the tab/app and return; confirm audio stops and can be restarted by a user gesture.
5. Trigger or simulate an audio error; confirm inline recovery.
6. Check touch targets, keyboard navigation where applicable, focus, and responsive layout.
7. Note whether pulse and rhythm layers are both audible and comfortable.

Record actual OS/browser versions. Do not claim support for untested combinations.

## 4. Five-person novice session

### Participants
Recruit five self-identified beginners with no assumed notation knowledge. Do not collect unnecessary personal information. Record anonymous participant code and device/browser only.

### Facilitation rule
Do not coach or explain the musical answer. You may repeat an on-screen instruction verbatim. Ask participants to think aloud.

### Tasks
1. Start R1 and listen to the pulse-only example.
2. Listen to pulse plus rhythm. Ask: “What stayed the same? What changed?”
3. Complete a beat-vs-rhythm discrimination item.
4. Complete a new discrimination item where the rhythm layer is louder or denser than the pulse.
5. Build the steady beat row from audio.
6. Add/select a rhythm layer with some sounds on beats and some between beats.
7. Complete a fresh-example task with changed timbre and tempo.
8. Replay an example and recover after one deliberately incorrect response.

### Observe
- Whether the learner identifies the invariant beat rather than the loudest/first/most frequent sound.
- Whether they assume rhythm sounds only occur between beats.
- Whether the grid clarifies or gives away the answer.
- Whether construction genuinely reflects listening.
- Whether feedback explains the feature and supports recovery.
- Whether the new example tests the same concept rather than memorised surface cues.
- Confusion, hesitation, audio comfort, and interaction failures.

### Formative targets
- At least 4/5 complete each core interaction without facilitator explanation.
- At least 4/5 explain in their own words what stays steady.
- At least 4/5 complete the fresh-example check, or the precise breakdown is documented and R1 is revised.
- All can replay and recover from an error without assistance.
- No critical device, audio, touch, keyboard, or layout failure on tested devices.

These are small-sample usability targets, not efficacy statistics or population estimates.

## 5. Recording template

For each task, record:
- Anonymous participant code.
- Device/browser/version.
- First response and eventual outcome.
- Exact words used to describe beat/rhythm (brief direct quote if useful).
- Observed misconception or hesitation.
- Whether facilitator intervention occurred.
- Audio/interaction/accessibility issue.
- Proposed revision.

## 6. Exit decision

R1 may proceed to representative lesson authoring only when:
- The prototype acceptance gate passes.
- Device results are recorded, with unresolved platform failures explicit.
- Five novice sessions are documented.
- The most important misunderstandings have either been fixed and retested or accepted as known limitations.

Do not claim learning efficacy from this test. Do not begin full application implementation solely because R1 passes.
