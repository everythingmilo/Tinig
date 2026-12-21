# R1 Prototype — Beat and Rhythm (corrected, PRE-017)

A single-file, dependency-free prototype of Tinig's first rhythm lesson. It conforms to `02_PRODUCT/FIRST_RHYTHM_LESSON_SPEC.md` and the gate in `06_QA_REVIEW/R1_REVISED_VALIDATION_PLAN.md`.

**Status: PRE-017 corrections applied to the PRE-016 build. Ready for independent review, physical-device checks and novice sessions. It has not been tested on any physical device, listened to by anyone, used with a screen reader, or tried with a learner.** It is a prototype for validation, not the app, and does not select a production stack.

## What PRE-017 changed

| Correction | Change |
|---|---|
| **A. First-beat exclusion removed** | Rhythm events may now coincide with any beat, including the first. The old rule was enforced in five places (rhythm validator, slot pool, a hidden "pulse first" branch, the distractor generator, the repair generator) plus a validator check; all are removed. No special accent is added: every pulse event is identical, and a coinciding rhythm event keeps its ordinary level. The ambiguity guards remain (the layer is never a steady pulse, never four evenly spaced events in a row, always some on-beat and some in-between events). |
| **B. Event-count bias removed** | The count relation between the rhythm layer and the pulse is now chosen explicitly: every session's five identification items contain exactly two where the pulse has more events, two where it has fewer, and one equal. "Choose the sound with more events" is right 50.00% of the time pooled (10,000 sessions). |
| **C. Four-beat row** | The eight-box grid is replaced by a row of four big beat boxes with a narrow dashed space after each. Between-beat events are marked in those spaces; on-the-beat events in the beat box. No subdivision vocabulary is used anywhere. |

Also fixed while testing (details in the report): a transfer-tempo comparison that omitted one clip of the same/different item, a repair item that forced beat one to be occupied, and between-beat spaces that were under the 24 px minimum target size at 320 px width.

## Open it

Open `index.html` in a current browser. For the most reliable Web Audio behaviour, serve the folder statically (for example `python3 -m http.server`) rather than opening a `file://` URL. There is no build step, no network access, no storage, and no external asset. Audio is synthesised in the browser.

Optional URL parameters (none are needed):

| Parameter | Effect |
|---|---|
| `?seed=N` | Reproducible examples. Without it, each session is random. |
| `?beats=4..16` | Length of the identification and same/different examples (default 8). Duration is a test variable per the spec. |
| `?passes=1..3` | How many times the four-beat build clip repeats (default 2). |
| `?debug=1` | Facilitator panel (seed, in-memory response log, a "simulate audio failure" button) and `window.TinigR1Debug` for scripted tests. **Off by default; the answer key is never shown on screen.** |

## Learner flow (unchanged from PRE-016)

| # | Screen | What the learner does |
|---|---|---|
| 1 | Listen | Hears the pulse alone, then the same pulse with another sound added. No answer legend, no beat row, no terms. |
| 2 | Spot what stays steady | First attempt at identifying the steady sound, before "beat" and "rhythm" appear. |
| 3 | Names | Plain-language definitions of beat and rhythm, with solo playback of each. |
| 4 | Practice 1–4 | Identify the beat when the other sound starts first; same/different beat; identify when the other sound is louder; identify when the other sound is busier. |
| 5 | Build | (A) On a four-beat row, mark every place the other sound plays. (B) Choose which of three rows matches. |
| 6 | New example | New sounds and a different speed: identify the beat, then fix a row that contains mistakes. |
| 7 | Complete | Explanatory summary. Not framed as mastery. |

Every response item: audio-dependent controls stay locked until the example has played fully once; the learner selects or marks, then presses **Check**; a wrong first response gets an explanation, solo playback of each layer, and a **fresh parallel item**. After two misses on a screen, **Continue** is offered. Replay is always free.

## The four-beat row

- **Four big boxes are the four beats.** Each shows a ■. There are no numbers on the boxes, so the first box is not marked out as special.
- **A narrow dashed space follows each beat** and means "the moment in between this beat and the next" (after the fourth beat, the pattern repeats).
- The learner marks where the *other* sound plays (●): in a big box if it lands right on that beat, in a dashed space if it falls in between. Positions are checked exactly against a generated target. Nothing grades tap timing.
- The playhead lights one whole beat at a time while the example plays. It sweeps uniformly and never indicates the answer.
- Screen readers get plain names such as "Beat 2 of 4" and "Between beat 2 and beat 3".

**Why the beat is drawn rather than marked:** with four boxes for four beats, "mark the beat" has only one possible answer, which is why the PRE-016 beat-row task had to use a half-beat grid to be failable. Under the four-beat representation, the construction a learner can get wrong is placing the other sound. That is a change from the earlier build step and is explained in the PRE-017 report.

## Design decisions worth knowing

- **Sound.** Four short synthesised voices in two pairs (low tick / high bell; low pluck / high whistle), equalised on an A-weighted energy index (0.06 dB apart when rendered), with a shared peak cap. Which voice is the pulse is balanced and randomised, so timbre and register do not identify the beat. Every pulse event is identical. A rhythm event that lands on beat one simply sounds with it, as on any other beat.
- **Rhythm layers.** Some events land on beats, some between; the layer is never itself a steady pulse; the count relation to the pulse is balanced as above; in one practice item the layer starts before the first beat; it is louder in one item.
- **Transfer.** New timbre pair; tempo at least 1.24× from every earlier tempo, including both clips of the same/different item; the repair row is denser (five events against three) and mostly on beats (against mostly between beats).
- **Playback state.** Persistent status pill, persistent **Stop**, volume slider, per-example Play/Replay/Stop with progress. Audio errors appear inline with **Try again**, are not counted as learner errors, and the example is not credited as heard. Backgrounding the tab or an audio-context interruption stops playback; a tap restarts it.
- **Not included (out of scope):** subdivision, note symbols, staff, solfège, meter, time signatures, other lessons, accounts, backend, analytics, a mastery engine, timing-graded tapping.

## Evidence levels — read this before relying on any claim

| Level | What it covers | Status |
|---|---|---|
| **Code-inspected** | Source review; no external URLs, storage APIs or dialogs. | Done |
| **Browser-tested (automated, headless Chromium 159 on Linux, mobile and desktop viewports)** | Everything in the PRE-017 report: stress tests over 10,000 sessions, interaction walkthroughs, the four-beat row, keyboard, responsive layout, reduced motion, axe-core, rendered-audio measurements. | Done |
| **Visual inspection** | Screenshots of the corrected screens, viewed by the author. | Done for the screens listed in the report |
| **Device-tested** | iOS Safari, Android Chrome, real desktop Chrome with real speakers or headphones. | **Not done** |
| **Learner-validated** | Five-person novice sessions per the validation plan. | **Not done** |

Nothing in this build has been **heard**. Loudness equalisation, comfort and audibility are computed and measured on rendered audio only. Headless Chromium is not iOS Safari: iOS silent-switch behaviour, interruption on calls or lock, and playhead alignment under real output latency are untested. No screen reader has been used.

## Known limitations

- Two-option items are 50% guessable per item. Read patterns across items; there is deliberately no score.
- **Onset order is still a partial cue.** Among items where one sound clearly starts first, the steady sound starts first about 62% of the time. Event count is balanced; onset order is not, and was outside PRE-017's scope.
- **Beat one is slightly more likely than later beats to have a rhythm event on it** (up to about 14 points more in the busiest item), an edge effect of the "no evenly spaced run" rule. No beat is ever excluded or forced.
- A no-listening guesser still has a small chance on any single construction item.
- At 320 px viewport width the beat boxes are about 38 px wide and the between-beat spaces about 26 px (all 68 px tall): above the 24 px WCAG 2.2 AA minimum, below the 44 px comfort target.
- The four-beat build clip repeats twice by default; whether examples are long enough is an open observation.
- Lesson length and fatigue are unmeasured.

## Manual device smoke test (still to do)

Use `../../06_QA_REVIEW/R1_REVISED_VALIDATION_PLAN.md` §3, plus on each device:

1. Load the page; confirm silence until the first Play.
2. Check Stop, volume (before and during playback) and Replay on each example type.
3. Background the app mid-playback and return; confirm audio stopped, nothing was credited as heard, and Play restarts it.
4. With `?debug=1`, press **Simulate audio failure on next Play**, then Play; confirm an inline error and a working **Try again**, and that no response was recorded.
5. Confirm both layers are audible and comfortable on the phone speaker and on headphones, including when a rhythm sound lands on a beat.
6. iPhone only: check playback with the silent switch on and off.
7. On the Build and Fix screens, check that the narrow between-beat spaces are easy to tap on a real phone.
8. Judge by ear whether the beat is still easy to find when the rhythm layer lands on beat one.

Record results in the validation plan. Do not claim support for untested browser or device combinations.

## Technical note

Native Web Audio is retained as a provisional choice for this spike only. This does not approve a production stack. See `../../04_TECHNICAL/BROWSER_AUDIO_FEASIBILITY.md`.