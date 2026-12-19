# Tinig — MVP Learning Experience Specification

**Status:** Delegated working specification, reconciled to PRE-014 on 2026-12-19; learner validation pending.  
**Depends on:** RS-01, RS-03, RS-05, `PRODUCT_STRATEGY_DRAFT.md`, `CURRICULUM_ARCHITECTURE.md`

## 1. MVP learning promise
A complete beginner can hear a short musical pattern, identify a meaningful difference, connect it to a simple visual or bounded notation representation, and reconstruct or apply it in a fresh example. The MVP demonstrates a coherent learning loop across rhythm and relative-pitch foundations; it is not a complete music theory course.

## 2. Learner starting point
Assume the learner cannot read standard notation and does not know note names, intervals, scales, or time signatures. They can listen and tap/select, but have no physical instrument, microphone, or MIDI device. Do not assume a particular age, musical culture, genre, or language.

## 3. Canonical MVP curriculum
See `CURRICULUM_ARCHITECTURE.md` and `MVP_CURRICULUM_MAP.md`.

Core lessons (13):
- Rhythm: R1 beat vs rhythm; R2 one-/two-beat sound duration; R3 held sound vs silent beat; R4 two even sounds sharing one beat; R5 rhythm reconstruction; R6 quarter and paired-eighth rhythm symbols.
- Relative pitch: P1 high/low; P2 up/down/same; P3 melodic contour; P4 adjacent movement vs skip; P5 relative pitch-map construction/reading.
- Integration: M1 rhythm vs melody layer attention; M2 optional integrated tune reconstruction capstone.

The recommended braid is R1 → R2 → R3 → P1 → P2 → P3 → R4 → R5 → P4 → P5 → R6 → M1 → M2. R1 and P1 are independent entry lessons; the learner can switch strands. M2 requires both dimensions and is optional. R7 (half-note/quarter-rest symbols) and P6 (clef-less staff) are deferred.

## 4. Reusable lesson logic
Aural anchor → attention cue → contrastive discovery → guided recognition/discrimination → name/represent → construction/reconstruction → fresh-example check → later review. Not every phase needs a separate screen. Each lesson should teach one primary listening distinction and add only the representation and vocabulary needed for that skill.

## 5. Representation and terminology
- Begin a concept with meaningful sound, then connect its representation; sound-first is a default, not a universal law.
- Explicitly teach notation conventions; do not assume noteheads, rests, staff positions, or spacing are self-explanatory.
- Keep audio and its corresponding visual close together and temporally aligned.
- Rhythm uses a horizontal beat grid, then a bounded conventional rhythm-symbol set (quarter and paired eighth notes).
- Pitch uses neutral relational language and a relative vertical pitch map. The map is a scaffold, not standard staff notation or a note-name system.
- Teach “adjacent move / skip” in plain language before optionally introducing “step / leap”; do not imply “step” means semitone.
- No solfège, note names, clefs, standard pitch staff, meter, or time signatures in the MVP.

## 6. Interaction and accessibility
- Play/replay/pause/stop and visible playing state; never autoplay before user gesture.
- Short, consistent-loudness examples; no startling sounds.
- Visual representations and labels; do not rely on colour alone.
- Clear instructions and controls; disclose when listening is essential.
- Large touch targets; mouse/keyboard support.
- Avoid timing-sensitive grading.
- Do not penalize replay; calm retry path; no hearts/energy gate.
- Audio failure voids the item and provides an inline retry path; it is not a learner error.

## 7. Assessment and progress
For each concept distinguish recognition, discrimination, construction/reconstruction, and fresh-example transfer. A correct multiple-choice answer alone is not evidence of transfer.

MVP progress states are Not started, In progress, and Completed. A non-blocking Review suggested marker may appear after a missed later retrieval item. Completion means the learner finished the lesson and its independent check; it is not a claim of permanent mastery.

Each lesson should include a small mixture of response formats and at least one independent check. Record first confirmed responses where useful for formative interpretation, but do not implement chance-adjusted scores, guessed-probability classes, rolling mastery ledgers, promotion/demotion thresholds, or a statistical learner model in the MVP.

Unit recaps are short (about 3–5 items), low-stakes, and do not block the other strand. M1 and M2 assess integration; M2 reports rhythm and pitch layers separately.

## 8. Review, retry, and remediation
- Replay is unlimited and unpenalised during learning.
- On a miss, explain the target feature, isolate it (pulse alone, layer solo, slow replay, pitch pair, or highlighted path), and offer a fresh parallel item.
- Repeated difficulty may trigger a simpler contrast or a switch to the other strand; no lockout or loss of progress.
- Offer a brief, skippable warm-up from prior material at a later session.
- Interleave earlier skills in later lessons and recaps.
- Use lesson distance and return-session context; do not hard-code 2/7/21-day intervals without task-specific evidence.
- A missed review does not erase completion or relock a lesson.

## 9. Validation and implementation gates
Full application implementation waits until:
1. R1 is revised to meet `FIRST_RHYTHM_LESSON_SPEC.md` and its prototype acceptance criteria.
2. Audio is checked on physical iOS Safari, Android Chrome, and desktop Chrome.
3. Revised R1 and representative R2/P1 lessons are tested with five self-identified beginners, without coaching.
4. Design/accessibility requirements are reviewed.
5. Technical architecture and stack are selected against validated learning interactions.

Five-person targets are formative usability/comprehension checks, not population efficacy evidence.

## 10. Evidence basis and limits
CE-01 to CE-09 in `01_RESEARCH/workstreams/curriculum-evidence-update.md` inform the current defaults. They support testing sound-to-symbol connections, explicit notation teaching, coordinated audio/visual layout, relative visual pitch scaffolds, retrieval, and spacing. They do not establish the optimal course order, the best pitch map, mastery thresholds, or exact review intervals. RES-002/003/004 remain research inputs, not independent proof of this exact sequence. Learning efficacy is unknown.
