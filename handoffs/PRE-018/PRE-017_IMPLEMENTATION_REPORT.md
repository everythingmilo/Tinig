# PRE-017 — R1 Bias and Representation Corrections: Implementation Report

**Task:** PRE-017 — targeted corrections to the PRE-016 R1 prototype
**Implementer:** Claude
**Date:** 2026-12-21
**Status:** All three corrections implemented, each with supporting automated evidence. **Returned for independent review. Not device-tested, not listened to, not screen-reader-tested, not learner-validated.**
**Repository actions:** none. Nothing committed, pushed, merged or deployed. The existing PR is untouched.
**Final file:** `prototype/r1/index.html`, 71,798 bytes, 1,017 lines, SHA-256 `cd128be714e07e3d…`. Every result below was produced against this exact file (hash checked before the final runs).

---

## 1. Summary

| | Correction | Result |
|---|---|---|
| **A** | Remove the first-beat exclusion | Done. The rule lived in **five places plus a validator check**, not one. All are removed. Rhythm events now coincide with beat one in 32–77% of identification items, with no accent added. |
| **B** | Remove event-count answer bias | Done. Every session has exactly two items where the pulse has more events, two where it has fewer, and one equal (10,000 of 10,000 sessions). "More events = beat" is right **50.00%** of the time pooled. **Not balanced within each item type** (see §6). |
| **C** | Four-beat row | Done. Four big beat boxes; a narrow dashed space after each marks "in between". No subdivision vocabulary. **This forced one change you should review:** the build step now asks the learner to place the *other* sound, not to mark the beat (see §4.1). |

The change is targeted. About 16% of lines changed (154 removed, 164 added). The synthesis, audio engine, player widget, choice and feedback components, and the anchor, names and completion screens are **byte-identical** to PRE-016. The identify screen differs by one line.

I also found and fixed **two defects that were in the PRE-016 build I returned** and corrected claims in that report (§7). Please read that section.

## 2. Files

| File | Status |
|---|---|
| `prototype/r1/index.html` | Revised (targeted) |
| `prototype/r1/README.md` | Rewritten to describe the four-beat row and the corrections |
| `PRE-017_IMPLEMENTATION_REPORT.md` | New (this report) |
| `evidence/` | New: test scripts, logs, result JSON, screenshots, and the PRE-016 base file used by one control test. Not part of the prototype; do not add to the repo without an owner decision. |

## 3. How each correction was implemented

### A — first-beat exclusion

The restriction was enforced in six places. Removing only the obvious rule would have left it active:

1. `rhythmOK`: `slots.indexOf(o.phase) >= 0 → reject` (the explicit rule).
2. `rhythmOK`: the `'pulseFirst'` branch, `slots[0] < 1 → reject`. This was a second, hidden way of forbidding beat-one overlap, and it applied to most identification items.
3. `genRhythm`: the slot pool excluded the first beat's slot.
4. `genLayerOptions`: distractors could never use the first beat's slot.
5. `genRepair`: a moved event could never land on the first beat.
6. `validateItem`: a check that flagged any rhythm event on beat one.

All six are removed, and the label `pulseFirst` no longer exists in the source (tested). Preserved: the ambiguity guards (layer never a steady pulse; no four evenly spaced events in a row; at least one on-beat and one in-between event). No accent is added: every pulse event is identical, and a coinciding rhythm event keeps its ordinary level (tested on real plans).

### B — event-count bias

`assignRelations()` gives each session's five identification items a count relation chosen up front (`relRange()` produces the count). The mix is always two `pulseMore`, two `pulseFewer`, one `equal`. G4, the deliberate "busier rhythm" item, is always `pulseFewer`; one of D1 or T1 is the other `pulseFewer`; the remaining three items (G1, G3, and whichever of D1/T1 is left) share `pulseMore`, `pulseMore`, `equal` in random order. G1 (rhythm starts first) and G3 (rhythm louder) never get `pulseFewer`, so no item stacks two conflicts. The same/different item now changes its count relation between A and B in every session. Fresh retries keep the same relation. The count relation is never relaxed to make generation succeed (the old fallback silently lowered counts; the new one throws).

### C — four-beat row

`makeRow()` replaces the eight-box grid. Four large beat boxes each show a ■; a narrow dashed space follows each beat. Marking a box means "the other sound plays right on this beat"; marking a dashed space means "it plays in between this beat and the next". There are no numerals on the boxes. Internally the same slot numbers are shared with the audio plan (a beat is an even slot, the space after it the next odd slot); the learner never sees them. The playhead lights one whole beat at a time. Screen readers hear "Beat 2 of 4" and "Between beat 2 and beat 3". Build A, the row-choice screen (rows drawn with `staticRow`) and the repair screen all use it.

## 4. Additional changes I made (documented, not silent)

### 4.1 Build A now marks the other sound, not the beat — **please review**

With four boxes for four beats, "mark the beat" has exactly one possible answer, which is why PRE-016 had to use a half-beat grid to make construction failable. Under the canonical four-beat row the beat is drawn and cannot be wrong; what a learner can get wrong is **where the other sound plays**. So Build A ("Build the rhythm row") asks the learner to mark that, Build B ("Pick the matching row") offers three rows, and the repair screen is a prefilled row. This departs from the spec sentence "construct the steady beat representation from audio". I see no way to satisfy both that sentence and "construction must be genuinely answerable incorrectly" with a four-cell beat row. Chance for a no-listening guesser is now about 1 in 56 on Build A at best (exact match of 3 sounds among 8 positions, and only if the guesser knows there are 3; otherwise lower) and 1 in 3 on Build B. That is better than PRE-016, though not zero.

### 4.2 Other changes

| Change | Why |
|---|---|
| Build items no longer use a pickup; build items are 3 events (A, B) and the repair item is 5 events | A 6-event repair item **forced beat one to be occupied in 100% of sessions** (the constraints could only be satisfied that way), the mirror image of the original cue. Found by the stress test. Density and onset relation still change at transfer (3 vs 5 events; 33% of the build items' sounds on a beat vs 60–80% in the repair item). |
| Transfer tempo direction is chosen per session; the same/different item changes tempo the opposite way | Fixes the PRE-016 defect in §7. |
| Between-beat spaces widened (0.6 → 0.7 of a beat box); panel padding reduced at ≤380 px | They were **23 px wide at 320 px**, below the 24 px WCAG 2.2 AA minimum. Now 26 px. |
| Anchor example's count relation is random; `pulseFirst` replaced everywhere | Same bias source as A/B. |
| Feedback text on the row screens rewritten | The old wording referred to the removed beat row; one message read "0 of your marks do not match". |
| `GEN_STATS` counter and `relRange`/`assignRelations` exposed under `?debug=1` | So the stress test can drive the real code. Not visible in normal mode. |

## 5. Acceptance criteria results

All evidence is automated (headless Chromium 159) or visual inspection by me. None is device, listening, screen-reader or learner evidence.

### A

| Criterion | Result | Evidence |
|---|---|---|
| Rhythm events can coincide with beat one | **Pass** | `a17_beat_one.log` (11/11); real D1 items over 400 seeds all scheduled at identical audio time |
| No beat systematically isolated as an answer cue | **Pass, with a residual** | Beat-one overlap 32.0% (G1) to 76.7% (G4); no item type has any beat at 0% or 100%. Residual: beat one is slightly *more* likely than later beats to be doubled (largest gap +14.1 points, G4). See §6. |
| Constraints still prevent invalid or ambiguous patterns | **Pass** | Unit tests reject a steady-pulse-like layer, four evenly spaced events, all-on-beat and all-between; **0 validation violations in 10,000 sessions × 9 item types**; 0 generation errors |
| No special beat-one accent | **Pass** | All pulse events identical in voice and level on every tested plan; coinciding rhythm event keeps its ordinary level; worst-case rendered peak (+5 dB layer overlapping beat one) below 1.0 before master gain |
| Existing interactions still work | **Pass** | 51/51 walkthrough assertions on each of 3 seeds (7, 2026, 99) |
| Restriction not reintroduced elsewhere | **Pass** | Source audit test (no `indexOf(o.phase)`, `s !== o.phase`, `x !== phase`, `beatTarget[0]`, `doubles beat one`, `pulseFirst`), with a control showing PRE-016 contained them |

### B

| Criterion | Result | Evidence |
|---|---|---|
| Count relations deliberately balanced | **Pass** | Pooled 40.0% pulseMore / 20.0% equal / 40.0% pulseFewer; **every one of 10,000 sessions** has exactly 2/1/2; realised ≠ assigned in 0 cases |
| A learner cannot reliably identify the pulse by choosing the sound with more events | **Pass pooled; not within item types** | "More events = beat" is right **50.00%** of decisive items overall, and exactly 2 of 4 in every session. By item: D1 40.5%, G1 100%, G3 100%, G4 0%, T1 39.6%. See §6. |
| Generator stress-tested across many seeds | **Pass** | 10,000 sessions (seeds 1–10,000) through the real screens; plus `?beats=` 4, 5, 6, 8, 10, 12, 16 × 400 sessions each (all clean, relation mix 40/20/40 at every length) |
| Distribution and limitations reported | **Pass** | §6 |
| Not solved by making examples identical | **Pass** | Rhythm-minus-pulse count differences range from −5 to +3; patterns vary |

### C

| Criterion | Result | Evidence |
|---|---|---|
| Main row visibly contains four primary beat positions | **Pass** | `c17_four_beat_row.log` C-1…C-9: four `.bcell`, one line, each ≥1.4× the width of a space, ■ drawn once per beat; screenshots |
| Between-beat events can be represented | **Pass** | C-6 (each space's centre lies between adjacent beat boxes), C-10…C-14 (marking, toggling, recorded positions, exact-match acceptance), C-15 (on-the-wrong-side diagnosis) |
| No implication of teaching a subdivision system | **Pass on vocabulary; a judgement call on form** | C-23: no subdivision, off-beat, fractional-beat, notation or meter words across 12 screens and 3 feedback states. The form still has four spaces beside four beats, which a reviewer may read as an implied subdivision. See §8, decision 2. |
| Instructions, labels and README updated | **Pass** | Screen text and accessible names updated; README rewritten and checked for stale eight-box descriptions |

## 6. Generator stress-test results

**Method.** `t17_gen.py` creates a session for each seed 1…10,000 and drives the lesson's real screens (`go(i)`), so item parameters cannot drift from what the learner sees. No audio is played. Results are deterministic and reproduce exactly on re-run.

**Validity.** 10,000 sessions; 0 generation errors; 0 validation violations; on-beat-share preference relaxed 0 times.

**Beat-one overlap** (percentage of items in which the rhythm layer coincides with each beat; beat one first):

| Item | Beat one | Per beat (8 beats) | Beat one − mean of others |
|---|---|---|---|
| D1 | 56.9 | 56.9 49.1 49.8 48.3 47.1 48.7 44.6 54.1 | +8.1 |
| G1 (rhythm starts first) | 32.0 | 32.0 30.3 32.4 32.5 32.0 32.6 32.5 34.3 | −0.4 |
| G3 (louder) | 37.8 | 37.8 36.0 35.5 35.3 35.0 36.0 34.5 36.8 | +2.3 |
| G4 (busier) | 76.7 | 76.7 62.9 63.8 61.6 60.5 64.0 54.0 70.8 | +14.1 |
| T1 | 63.1 | 63.1 53.7 54.8 51.6 52.8 53.1 47.9 58.4 | +9.9 |
| Build A (4 beats) | 30.1 | 30.1 24.4 19.9 25.6 | +6.7 |
| Build B (4 beats) | 29.7 | 29.7 25.3 20.4 24.5 | +6.2 |
| Fix row (4 beats) | 84.0 | 84.0 79.5 74.1 78.5 | +6.6 |

**Count relation** (pulse has more / equal / fewer events than the rhythm layer):

| Item | pulseMore | equal | pulseFewer | "more events = beat" right |
|---|---|---|---|---|
| D1 | 33.8% | 16.4% | 49.8% | 40.5% |
| G1 | 67.0% | 33.0% | 0% | 100% |
| G3 | 66.3% | 33.7% | 0% | 100% |
| G4 | 0% | 0% | 100% | 0% |
| T1 | 32.9% | 16.9% | 50.2% | 39.6% |
| **Pooled** | **40.0%** | **20.0%** | **40.0%** | **50.00%** |

Per-session composition: `{equal 1, pulseFewer 2, pulseMore 2}` in 10,000 of 10,000 sessions.

**Unchanged properties still hold:** correct option position 49.2–50.8% first on every item type; pulse voice low/high 49.8–50.4%; same/different correct answer "same" in 50.4% of sessions; 0 sessions violating the transfer invariants (tempo ≥1.24× from every earlier clip including both same/different clips, new timbre pair, repair denser and more on-beat than the build items, repair starts wrong).

**Remaining limitations of the generator:**

- **Count balance is across the lesson, not within each item type.** G1 and G3 never have the pulse with fewer events, and G4 always does, so a learner who knew the item order could exploit it. A learner inside one session cannot tell which item is which. Making it fully independent would mean stacking conflicts (for example a louder layer that is also busier), or redefining G4. That is your call.
- **Onset order is still a partial cue.** Among items where one sound clearly starts first (rhythm-first 10,000, pulse-first 16,547; the other 23,453 start together), the steady sound starts first 62% of the time. PRE-017 asked only about event count, so I did not change this. It is the same known problem class and I recommend a follow-up.
- **Beat one is mildly favoured for overlap** (see table). It is an edge effect of the "no evenly spaced run" rule. It is the opposite of isolation, and it carries no information about *which sound* is the beat, but it is not perfectly uniform.
- Statistics describe the generator, not how anything sounds. Nothing here shows the pulse is easy or hard to hear when a rhythm event lands on beat one. That needs listening.

## 7. Corrections to my PRE-016 report, and defects found this round

**Claims in the PRE-016 report that were wrong:**

1. *"No rhythm event ever doubles beat one"* was presented as a strength. It was the defect the review found: a guaranteed-empty first beat is a listening cue. I read "no beat-one accent" as "keep beat one empty".
2. *"Tempo at least 1.24× different from every earlier item"* was **untrue for 2,138 of 10,000 sessions (21%)**. The same/different item's second clip (up to 110 bpm) was never included in the comparison, so the transfer tempo could equal it. I had tested only against the base tempos. Fixed in this build and verified on 10,000 sessions.

**Defects found and fixed in this round:**

| Defect | How found |
|---|---|
| Repair item forced beat one occupied (100% of sessions) | Stress test |
| Transfer tempo comparison incomplete (above) | Stress test invariant |
| Between-beat spaces 23 px wide at 320 px | Responsive measurement |
| **Literal "null" text on the repair screen.** The same bug class as last round (an optional element passed straight to `append`). I fixed `head()` before but reintroduced the pattern in the new code. | **Visual inspection of a screenshot.** No automated check looked for it. |
| Awkward feedback wording ("0 of your marks do not match") | Visual inspection |

The "null" bug is now covered by a regression test (C-25: scans all screens and feedback states for `null`, `undefined`, `NaN`, `[object`). I confirmed the test fails against a copy with the bug re-introduced and passes on the fix.

**Process problems, disclosed:** a stress-test run died silently while three walkthroughs ran alongside it (empty log); I discarded it and re-ran in the foreground. Two of my own test scripts had bugs (a Check button pressed before a mark; a null anchor item), fixed and re-run. Results cited here come only from runs that completed against the final file.

## 8. Validation requirements and tests not performed

| # | Required | Done | Evidence |
|---|---|---|---|
| 1 | JavaScript syntax check | ✓ | `logs/syntax.log` (Node 22 `--check` on the extracted script) |
| 2 | Existing browser interaction tests | ✓ | `flow17_{7,2026,99}.log`: 51/51 each; `err_kb17.log`: 21/21; `susp17.log` |
| 3 | Generator stress tests across seeds | ✓ | `gen17_stress.log` (10,000 seeds); `beats17.log` |
| 4 | Beat-one overlap possible | ✓ | `a17_beat_one.log` (11/11) |
| 5 | Event-count distribution | ✓ | §6; `gen17_stress.log` |
| 6 | Four-beat interface and between-beat placement | ✓ | `c17_four_beat_row.log` (25/25); screenshots |
| 7 | Responsive at previous widths | ✓ | 320/360/390/768/1280 px, 12 screens each, no horizontal overflow (`resp17.log`) |
| 8 | Accessibility incl. keyboard and reduced motion | partly | axe-core 4.14.1, 0 violations on 12 screens × 2 widths + 2 answered states; keyboard on buttons, radios and row; focus ring and focus management; reduced motion (0 animated elements). **No real assistive technology.** |

**Row sizes (px).** Beat box × between-beat space width: 320 px → 38 × 26; 360 px → 44 × 30; 390 px → 44 × 31; 768 px → 96 × 67; 1280 px → 90 × 63. Height 68–72. Every control meets the 24 px minimum; beat boxes at 320 px and spaces at all phone widths are under the 44 px comfort target.

**Evidence type legend:** *automated* = scripts in `evidence/`; *visual* = screenshots in `evidence/screenshots/` viewed by me.

**Not performed:**

- Physical devices (iOS Safari, Android Chrome, real desktop with speakers or headphones); Safari/WebKit and Firefox at all.
- **Listening.** No one has heard this build. Nothing shows the beat is easy to hear when a rhythm sound lands on beat one, that loudness equalisation holds by ear, or that sounds are comfortable on phone speakers.
- Screen readers (VoiceOver, TalkBack, NVDA, JAWS); forced-colours/high-contrast; 200% zoom and large-text settings; landscape orientation.
- Real backgrounding, call/lock interruption and iOS silent-switch behaviour. Backgrounding was simulated with an event and interruption with `AudioContext.suspend()`.
- Novice sessions (the ≥4/5 completion criteria in the validation plan).
- Full walkthroughs at example lengths other than the default 8 beats and with `?passes=` other than 2. Other lengths were tested at generation level only.
- Any statistical test beyond descriptive rates.

## 9. Owner decisions needed

1. **Build A now marks the other sound, not the beat (§4.1).** Accept, or specify another way to make construction failable on a four-beat row.
2. **Dashed between-beat spaces.** Accept as the representation of "between beats", or choose another form (for example markers that appear only on request). The vocabulary is clean; the form is a judgement call.
3. **Onset order (62% pulse-first).** Authorise a follow-up task, or accept as a known cue.
4. **Count balance across the lesson versus within each item type (§6).** Accept, or allow stacked conflicts.
5. **Beat boxes 38 px wide at 320 px.** Accept, or require a different layout on very small phones.

## 10. Next action

1. Independent review of this build and decisions 1–5 above.
2. Physical-device smoke test (checklist in the README), with particular attention to hearing beat-one overlaps and tapping the narrow spaces on a real phone.
3. Novice sessions per the validation plan.

Stopping here per the boundaries. No R2/P1, no production decisions, no GitHub actions.

## Appendix — reproducing the evidence

Scripts expect the prototype at `/home/claude/work17/index.html`; edit the path to use another location. Playwright and Chromium are required; axe-core was installed outside the prototype.

```
python3 syntax_check.py index.html
python3 t17_gen.py 10000              # generator stress test (≈3 min)
python3 t17_beats.py                  # example-length variable
python3 t17_a.py                      # correction A
python3 t17_row.py                    # correction C (+ vocabulary and stray-text scans)
python3 t17_flow.py 7                 # full walkthrough, real time (also 2026, 99)
python3 t17_err_kb.py ; python3 t17_susp.py
python3 t17_resp.py ; python3 t17_axe.py
python3 t17_audio.py ; python3 t17_shots.py
```