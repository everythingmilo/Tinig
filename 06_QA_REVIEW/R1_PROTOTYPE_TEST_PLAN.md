# R1 Prototype — QA and Formative Test Plan

**Status:** Test plan ready; no participant or physical-device tests completed  
**Updated:** 2026-12-18

## 1. Scope

Validate the first lesson, **R1 — Find the Steady Beat**, for comprehension, interaction clarity, audio behavior, and responsive usability. This is formative usability testing, not a learning-efficacy study.

Prototype: `prototype/r1/index.html`

## 2. Smoke-test checklist

| ID | Test | Expected result | Status |
|---|---|---|---|
| SM-01 | Load page | No sound plays automatically | Code review: pass |
| SM-02 | Press Play pulse | Four evenly spaced tones play | Pending runtime test |
| SM-02a | Adjust volume slider | Master output level changes without restarting lesson | Code review: pass |
| SM-02b | Press Stop audio during playback | Scheduled tones stop | Code review: pass |
| SM-02c | Set volume before first playback | Initial master gain uses the selected slider value | Code review: pass |
| SM-02d | Recover after AudioContext is closed/interrupted | Closed context is recreated; suspended context is resumed after explicit play | Code review: pass for closed/suspended logic; device runtime pending |
| SM-03 | Press Play both | Same pulse plus additional sounds | Pending runtime test |
| SM-04 | Answer recognition correctly | Explanatory feedback appears; Continue enables | Code review: pass |
| SM-05 | Answer recognition incorrectly | Helpful retry feedback appears; Continue stays disabled | Code review: pass |
| SM-06 | Construct four beat markers | Continue enables only after all four markers are placed | Code review: pass |
| SM-07 | Select rhythm overlay | Correct selection explains the distinction; next stage becomes available | Code review: pass |
| SM-08 | Complete novel transfer item | Completion state appears | Code review: pass |
| SM-09 | Replay lesson | Returns to lesson start | Code review: pass |
| SM-10 | Narrow viewport | No intentional horizontal overflow; controls remain usable | Visual test pending |
| SM-11 | Keyboard navigation | Buttons reachable and focus visible | Code review: pass |
| SM-12 | Reduced motion | No essential information depends on motion | Code review: pass |
| SM-13 | Progress and screen change accessibility | Progress exposes a value; each new lesson stage moves focus to its heading | Code review: pass |

**Validation boundary:** “Code review: pass” means inspected in source and script syntax-checked. Static checks currently pass: JavaScript parses, static HTML IDs are unique, global audio controls are present, and no autoplay attribute exists. This is not a substitute for running the page in a browser.

## 3. Browser/device matrix

| Device | Browser | Version / OS | Audio start | Replay | Background/return | Layout/touch | Result |
|---|---|---|---|---|---|---|---|
| iPhone/iPad | Safari | Record during test | Pending | Pending | Pending | Pending | Not tested |
| Android phone/tablet | Chrome | Record during test | Pending | Pending | Pending | Pending | Not tested |
| Desktop | Chrome | Record during test | Pending | Pending | Pending | Pending | Not tested |

Test explicit first-play gesture, replay, tab background/return, screen lock/unlock, volume, and recovery after interruption.

## 4. Five-person novice usability protocol

Recruit five people who self-identify as beginners and have no assumed notation knowledge. Do not coach them through the interface. Ask them to think aloud; facilitator may repeat the on-screen instruction but must not explain the answer.

### Tasks
1. Start the lesson and listen to both examples.
2. Explain what they think is steady and what changes.
3. Answer the recognition question.
4. Construct the four-beat pulse and choose a rhythm layer.
5. Complete the new-example transfer task.
6. Replay an example and recover from one deliberately incorrect answer.

### Observe
- First-click success and confusion.
- Whether the learner distinguishes beat from rhythm in their own words.
- Whether the pulse visual clarifies or distracts.
- Whether the construction task is understood without explanation.
- Whether feedback helps the learner recover.
- Whether the transfer answer relies on listening or guessing from visual layout.
- Audio comfort, loudness, and replay discoverability.

### Success thresholds (formative targets)
- At least 4/5 complete each core interaction without facilitator explanation.
- At least 4/5 explain in their own words what stays steady.
- At least 4/5 complete the novel transfer item, or the exact breakdown is documented and the lesson revised.
- All participants can replay audio and recover from an error without assistance.
- No critical playback, touch, or layout failure on tested devices.

### Recording template
For each participant, record an anonymous code, device/browser, task outcome, direct quote (if useful), observed hesitation/error, facilitator intervention (if any), and proposed revision. Do not collect unnecessary personal information.

## 5. Known prototype issues / hypotheses

- Oscillator tones are functional placeholders, not final sound design.
- Pulse and extra rhythm sounds may need clearer timbral separation.
- The current construction interaction uses a visual selection task, not real-time tapping.
- The prototype uses one generated tempo and four beats; transfer/generalization is narrow.
- No screen-reader usability test has been performed.

## 6. Exit decision

Do not claim R1 validated until physical-device checks and five-person novice testing are documented. Revise the lesson if learners confuse the steady beat with the changing rhythm, or if the visual representation allows correct answers without listening.
