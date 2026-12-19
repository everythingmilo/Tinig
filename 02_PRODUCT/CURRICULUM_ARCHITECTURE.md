# Tinig — Canonical MVP Curriculum Architecture

**Status:** Reconciled working architecture — delegated default, pending learner validation and owner override  
**Version:** 1.0-draft  
**Updated:** 2026-12-19  
**Supersedes:** The curriculum outline in `MVP_LEARNING_SPEC.md` as the course-structure reference; it does not erase the original outline or PRE-014 proposal.  
**Inputs:** PRE-014 Claude proposal (independent, unapproved); `MVP_LEARNING_SPEC.md`; `FIRST_RHYTHM_LESSON_SPEC.md`; `CURRICULUM_ARCHITECTURE_TASK.md`; research synthesis and curriculum-evidence workstreams.

## 1. Executive decision

Tinig's MVP will teach two related but initially distinct foundations: **rhythm** and **relative pitch/tonal movement**. The recommended course is a **braided sequence of short units**, not a rigid rhythm-only block followed by a pitch-only block, and not fully integrated from the first lesson. Each lesson focuses on one perceptual distinction and connects it to a simple representation only when that representation has a clear job.

The canonical core contains **13 lessons**, including a short integrated capstone. It retains the existing R1 prototype as a starting point, not as validated instructional content. A small rhythm-notation extension may follow the core; standard pitch staff notation, clefs, note names, solfège, meter, harmony, and advanced rhythm are outside this MVP.

**Learning loop:** listen → notice a contrast → identify/name → represent → construct or reconstruct → try a meaningfully new example → revisit later.

**Progression principle:** a learner should not be trapped by a difficult strand. Rhythm and pitch foundations remain independently navigable; the integrated capstone is an optional final challenge after both foundations are completed. Completing one strand is reported honestly as strand completion, not full-course mastery.

This is a product architecture hypothesis. It is not a validated curriculum or a claim of measured learning efficacy.

## 2. Reconciliation of Claude's PRE-014 proposal

The proposal is valuable as a detailed design exploration. The following decisions reconcile it with Tinig's existing product constraints and evidence.

| Proposal element | Decision | Rationale |
|---|---|---|
| Braided rhythm/pitch course | **Accept, simplify** | Provides variety and natural revisiting without forcing integration before each dimension can be heard. No evidence establishes it as universally superior; test with novices. |
| Rhythm-first opening | **Accept as a reversible default** | R1 already exists and pulse can be explored without pitch discrimination. This is a practical starting point, not a research-established sequence. P1 remains independently available after R1. |
| Add silent beats; measure duration in beats | **Accept** | Prevents the misconception that every beat must contain an onset; duration needs a stable beat reference. |
| Melody contour before step/leap | **Accept** | Direction and overall shape provide an audible/visual foundation before distance terminology. |
| Five-position relative pitch map | **Accept as a prototype hypothesis** | Position-based pitch maps are plausible for short monophonic tasks (CE-07), but their transfer and terminology need testing. |
| Clef-less five-line staff (P6) in MVP | **Defer** | A staff without a clef has no conventional absolute pitch meaning and risks teaching a bespoke notation system that is not yet a useful bridge to ordinary reading. Revisit when clef and note-name teaching can be designed together. |
| Rhythm notation (quarter/eighth values) | **Accept, bounded** | It connects heard rhythm to conventional symbols without requiring full notation literacy. Do not claim comprehensive notation competence. |
| R7 half-note/rest-symbol lesson | **Defer as an optional extension** | The sound concepts (held duration and silence) remain in the core; adding more symbol vocabulary is not required to demonstrate the first sound-to-rhythm-symbol bridge. |
| No solfège, note names, scale degrees, meter, time signatures, or harmony in MVP | **Accept** | These labels have no essential job in the core outcomes and would add vocabulary/load before a tonal framework exists. |
| 15-lesson / 5-check structure | **Simplify to 13 lessons and lightweight checks** | Separate ten-item checks and large lesson-specific prove blocks add authoring and scoring complexity disproportionate to a personal portfolio MVP. |
| Nine-item Prove block, chance-adjusted score, guessing classes, rolling ledger, five mastery states | **Reject for MVP implementation; retain as research options** | The formula depends on a simplified knows-or-guesses model and unvalidated item chance classes. It creates false precision and a complex evidence engine before any novice data exists. |
| First-attempt evidence, construction, transfer | **Accept as assessment principles, simplify** | Record the first confirmed response for formative interpretation; require more than recognition to demonstrate a skill. Do not use a probabilistic mastery score. |
| Fixed 2/7/21-day review schedule | **Reject as a hard-coded MVP rule** | Evidence supports spacing in some music-learning contexts, not those exact intervals for Tinig micro-skills. Use low-friction lesson-distance and return-session review. |
| Latched unlocking and no punitive mechanics | **Accept** | Learners should not lose access or be punished for errors. |
| Alternate-strand escape route | **Accept** | Lets learners continue while a specific skill needs work. |
| Rhythm-only completion route | **Accept as a named strand outcome** | Do not make pitch difficulty a dead end. The integrated capstone remains optional and clearly requires both dimensions. |
| Detailed exercise family catalogue | **Simplify** | Use a small set of reusable interactions; introduce a new interaction only when it measures a distinct skill. |
| R1 prototype critique | **Accept as a blocking revision brief** | The current code has answer leaks, retry-by-elimination, weak construction, and misleading audio cues. Do not treat it as mastery evidence or expand it before R1 is revised and tested. |

## 3. Intended learner and outcomes

### Learner assumptions

- Absolute beginner or near-beginner; no notation, instrument, note-name, or theory vocabulary assumed.
- Self-directed use on a touch-first responsive web app; mouse and keyboard also supported.
- Headphones or speakers available for listening tasks; no physical instrument, microphone, MIDI, or singing assessment.
- Short, interruptible sessions; replay is free; errors receive explanatory feedback.
- No age, genre, language, or musical-culture assumption.

### Core outcomes

By completing the core path, a learner should be able to:

1. Distinguish a steady beat from the rhythm played over it.
2. Describe a sound as lasting one or two beats, and distinguish a held sound from a silent beat.
3. Hear one beat divided into two even sounds and reconstruct a short rhythm from a constrained set of building blocks.
4. Compare pitches by relative height; track up, down, and repeated notes.
5. Recognise a melody's contour, distinguish adjacent scale movement from a skip on a taught pitch map, and represent a short melody on that map.
6. Connect a heard simple rhythm to a small set of conventional rhythm symbols.
7. Attend separately to rhythm and pitch in a short generated tune and reconstruct both layers in a new example.

### Explicit non-outcomes

No absolute pitch, named intervals, key signatures, scale theory, chords/harmony, meter/time signatures, full staff-reading fluency, instrument performance, singing, composition editor, extensive dictation, or timing-graded tapping.

## 4. Course architecture and sequence

| Unit | Strand | Lessons | Purpose | Exit capability |
|---|---|---|---|---|
| U1 — Beat and Sound | Rhythm | R1, R2, R3 | Establish beat as a temporal frame; introduce duration and silence against it. | Hear beat/rhythm distinction; identify one-/two-beat sounds and silent beats. |
| U2 — Pitch and Shape | Pitch | P1, P2, P3 | Establish relative pitch height, direction, and contour. | Compare pitch height and recognise/build simple melodic shapes. |
| U3 — Rhythm Patterns | Rhythm | R4, R5 | Add subdivision and consolidate the core rhythm building blocks. | Hear two sounds sharing one beat; reconstruct a short rhythm. |
| U4 — Pitch Movement | Pitch | P4, P5 | Measure movement on a constrained pitch map and place a melody. | Distinguish adjacent movement from a skip; map a heard melody. |
| U5 — Reading and Combining | Mixed | R6, M1, M2 | Connect rhythm to simple notation, then separate and recombine the two dimensions. | Read/write a small rhythm vocabulary; complete an optional integrated tune challenge. |

### Recommended path

`R1 → R2 → R3 → P1 → P2 → P3 → R4 → R5 → P4 → P5 → R6 → M1 → M2`

This is a recommended path, not a claim that every learner must finish one unit before seeing another. R1 and P1 are the two entry lessons; after R1, offer P1 as an alternate next step. Keep the two strands independently navigable. M1 requires R5 and P5; M2 is the integrated capstone and requires both dimensions to have been introduced.

## 5. Prerequisites and unlock rules

| Lesson | Hard prerequisites | Soft support |
|---|---|---|
| R1 | None | — |
| R2 | R1 | — |
| R3 | R2 | — |
| P1 | None | — |
| P2 | P1 | R1's left-to-right time convention |
| P3 | P2 | — |
| R4 | R1 | R2's one-beat frame |
| R5 | R2, R3, R4 | — |
| P4 | P3 | — |
| P5 | P3, P4 | — |
| R6 | R4, R5 | R3 if a later rest-symbol extension is added |
| M1 | R5, P5 | — |
| M2 | M1 | R6 |

**Rules**
- Unlocks are latched: once a lesson is available, it does not relock.
- A learner can switch strands at any time after the opening lesson.
- A practice miss never blocks a unit check or the other strand.
- No high-stakes skill-state model gates access in the MVP.
- M2 is optional. A learner may complete the rhythm strand or pitch strand independently and see that result without being labelled as having completed the integrated course.

## 6. Lesson design blueprint

Every lesson is authored from the same instructional logic, but not every phase needs a separate screen.

1. **Aural anchor:** play one short, clean example. Do not front-load terminology.
2. **Attention cue:** tell the learner what to notice, without revealing the answer.
3. **Contrast:** compare a minimal pair or two examples that differ in the target feature.
4. **Guided practice:** recognition and discrimination with replay and clear feedback.
5. **Name and represent:** introduce only the vocabulary and visual representation needed for the target skill; connect it directly to the sound.
6. **Construct/reconstruct:** let the learner build, order, place, or repair a representation.
7. **Independent check:** include at least one fresh example with a changed surface feature; include a construction or production response where the skill permits.
8. **Revisit hook:** record the skill/lesson as available for later low-stakes review.

### Lesson length

Do not set a fixed minute target before observation. Author only enough items to provide varied practice and one meaningful independent check. Test actual completion time and fatigue with beginners; split a lesson if the learner must hold too many new concepts or representations at once.

### Representation rules

- Sound first is a design default, not a universal rule (CE-01).
- Introduce one representation at a time and explicitly teach its conventions (CE-02).
- Keep the audio and the representation it explains spatially and temporally aligned (CE-03).
- Use the horizontal beat grid for rhythm and a relative vertical pitch map for melody. Do not rely on colour alone.
- The pitch map is a scaffold, not standard staff notation and not a replacement for it (CE-07).
- Do not introduce a clef-less staff in the MVP. Defer standard pitch notation until a coherent clef/note-name sequence is ready.

## 7. Exercise pattern library

Use a small reusable set:

| Pattern | Learner action | Best used for | Design guardrail |
|---|---|---|---|
| Hear and choose | Choose which example or representation matches the sound. | Recognition | Avoid two-option coin flips as sole evidence; randomise positions and balance options. |
| Same or different | Compare two clips and identify whether the target feature changed. | Discrimination | Balance same/different; use genuinely identical event lists for “same”. |
| Order or classify | Order pitches by height; classify movement or rhythm blocks. | Perceptual ordering | Keep distractors tied to plausible misconceptions, not visual oddities. |
| Build from sound | Construct a grid, rhythm, or pitch path after listening. | Construction/recall | Make the task genuinely answerable incorrectly; validate the generated target and learner response. |
| Find and repair | Identify the beat/note/block that differs and correct it. | Error detection | Change one intended feature at a time. |
| Read to hear / hear to represent | Match a written rhythm to audio or audio to symbols. | Sound-symbol mapping | Teach each symbol explicitly; keep the audio and symbols adjacent. |
| Isolate a layer | Listen to rhythm or pitch alone, then return to the combined example. | Integrated listening and remediation | Use only when the target is layer separation; avoid unnecessary simultaneous displays. |

### Rules for scored or independent-check items

- Audio-dependent response controls remain unavailable until the example has played fully once.
- Include a clear Check/Confirm action so an accidental tap is not treated as a considered response.
- After an incorrect response, explain the feature and offer a fresh parallel example; do not allow repeated guessing on the same item to masquerade as understanding.
- Randomise answer positions and avoid answer wording, length, colour, or layout cues.
- Use equalised loudness and vary irrelevant timbre/register/tempo only when those are not the target.
- If audio fails, void the item and offer a retry; technical failure is not a learning error.
- No timing-graded input in the MVP.

## 8. Assessment and progress model

### What counts as evidence

A lesson should include a small mixture of:
- recognition or matching;
- discrimination between close examples;
- construction/reconstruction where the concept permits;
- one fresh example with at least one meaningful surface change (timbre, tempo, register, ordering, or pattern).

A learner's first confirmed response is useful formative evidence. It is not a calibrated measure of latent knowledge. Later attempts are practice evidence and should not be presented as proof that the original item was mastered.

### MVP progress states

Use simple, transparent lesson states:
- **Not started**
- **In progress**
- **Completed**

Optionally show a non-blocking **Review suggested** marker when a learner misses a later retrieval item. Do not implement the proposal's chance-adjusted score, item guess-probability classes, 12-item rolling ledger, five skill states, promotion/demotion thresholds, or psychometric language in the MVP.

A completed lesson means the learner finished the instructional flow and its independent check. It does **not** mean the learner has demonstrated permanent mastery. Unit progress is a course-navigation aid, not a test score.

### Unit and capstone checks

- End each foundational unit with a short mixed recap (about 3–5 fresh or interleaved items); it is low-stakes and does not block the next strand.
- Do not build separate 10-item unit exams in the first implementation.
- M1 checks whether the learner can tell whether rhythm, pitch, or both changed in a combined example.
- M2 asks the learner to reconstruct the rhythm and pitch layers of a new short tune. Report each layer separately; do not hide a weakness in one dimension behind success in the other.

## 9. Review and remediation

- Replay is unlimited and unpenalised during learning.
- On a miss, isolate the relevant feature (pulse alone, rhythm layer alone, slow playback, pitch pair, highlighted path, or layer solo), explain briefly, then offer a fresh item.
- If a learner struggles repeatedly, offer a simpler contrast or a switch to the other strand; do not use hearts, timers, cooldowns, streak loss, or lesson lockouts.
- At the start of a later session, offer a brief, skippable warm-up from previously completed material.
- Interleave earlier skills in later lessons and unit recaps.
- Use lesson distance and return-session context to prompt review. Do not hard-code 2/7/21-day intervals until task-specific evidence supports them.
- A missed delayed review does not erase completion or relock a lesson.

## 10. Notation, pitch language, and scope decisions

| Topic | MVP decision |
|---|---|
| Rhythm | Teach beat, duration, silent beat, two-even-sounds subdivision, and a bounded symbol set: quarter note and paired eighth notes. |
| Rests / half notes | The sound concepts are taught in R2/R3; their standard symbols are a possible small extension (R7), not a prerequisite for the core. |
| Pitch | Use neutral relational language: higher/lower, up/down/same, contour, adjacent move/skip. |
| Pitch map | Use a small relative vertical map for short monophonic patterns. Validate the “ladder/rung” metaphor; it is not a standard notation system. |
| Step/leap | Introduce the plain-language contrast first. If using “step/leap”, define it explicitly as adjacent scale-position versus skipping one or more positions in this map; do not imply semitone distance. |
| Solfège / scale degrees | None in MVP. Revisit only when a home-tone/key context is taught. |
| Letter names / clefs / staff | Defer together; do not teach an un-cleffed staff as if it were ordinary pitch notation. |
| Meter / time signatures | Defer. Do not imply that every piece of music has four beats; four-beat grids are a constrained exercise format only. |
| Tempo / dynamics | Use tempo/loudness as controlled variables in examples, not as vocabulary objectives. |

## 11. Long-term roadmap (not MVP commitments)

1. Meter and beat grouping (2, 3, 4; time signatures).
2. Expanded rhythm values (rests, ties, dots, sixteenths, triplets, syncopation).
3. Home tone, tonal centre, diatonic scale, movable-do or scale-degree system after a switch test.
4. Named intervals after a scale framework.
5. Conventional pitch notation: clefs, note names, accidentals, ledger lines, keyboard map.
6. Basic harmony and chord quality.
7. Longer melodic/rhythmic dictation and composition tools.
8. Optional timing-based rhythm interactions only after latency/accessibility testing.

This roadmap is deliberately separate from the MVP and is not a delivery commitment.

## 12. Research basis and confidence

| Evidence | What it supports | What it does not establish |
|---|---|---|
| CE-01: sound-before-symbol literature | Start concepts with meaningful sound and connect symbols to known sounds. | A universal sound-first rule or a single best sequence. |
| CE-02: notation misconceptions in untrained learners | Explicitly teach notation conventions and check understanding. | That all beginners share the same misconceptions. |
| CE-03: auditory/visual integration | Keep related sound, notation, and explanation coordinated. | That more simultaneous representations are always better. |
| CE-04: pitch notation and aural image | Connect pitch representations to anticipated/heard sound. | That the proposed pitch-map-to-staff bridge is validated. |
| CE-05: spaced melody learning | Revisit material across sessions. | Optimal intervals for Tinig's beginner micro-skills. |
| CE-06: retrieval practice in music pedagogy | Include low-stakes retrieval and reconstruction. | A controlled efficacy result for Tinig's audience/tasks. |
| CE-07: alternative notation comparison | A position-based pitch map is plausible for short monophonic tasks. | Long-term transfer or superiority of the proposed five-position map. |
| CE-08: solfège-system review/pilot | Systems serve different purposes; no universal winner established. | Which system is best for Tinig. |
| CE-09: graphic rhythm curriculum guidance | Graphic rhythm scaffolds can precede standard note values in some curricula. | A controlled adult web-app result. |

Additional context: the supplied RES-002/003/004 reports are inputs, not independent proof. The current research synthesis is a focused review, not a systematic review. The proposal's reconstructed VE identifiers are not adopted as canonical citations; use the repository's CE/PS source IDs.

## 13. Validation gates

Before production implementation:
1. Revise R1 against `FIRST_RHYTHM_LESSON_SPEC.md` and this architecture; do not copy the current prototype's assessment logic.
2. Run the physical-device audio test matrix: iOS Safari, Android Chrome, desktop Chrome.
3. Test revised R1 and representative R2/P1 lessons with five self-identified beginners using think-aloud, without coaching.
4. Observe whether learners distinguish beat from rhythm, understand one-/two-beat duration, hear high/low and contour, and can use the pitch map without unexplained terminology.
5. Test whether the braided sequence is tolerable and whether learners can switch strands naturally.
6. Review keyboard, screen-reader, touch-target, reduced-motion, and non-colour cues.
7. Only then finalise implementation stack and assign full lesson authoring/implementation.

Five-person targets are formative usability/comprehension checks, not efficacy evidence or population estimates.

## 14. Open decisions and risks

| ID | Question / risk | Current default | What would resolve it |
|---|---|---|---|
| CUR-01 | Is rhythm notation alone enough to satisfy “basic notation” in D-007 for MVP? | Treat quarter/eighth rhythm symbols plus relative pitch mapping as the bounded MVP notation bridge; no pitch staff. | Owner review and novice comprehension test. |
| CUR-02 | Does the five-position map and “rung” metaphor make sense? | Use only in prototype lessons; test before scaling. | Think-aloud on P3–P5. |
| CUR-03 | Does “step/leap” confuse scale steps with semitone steps? | Teach “adjacent move / skip” first; formal terms secondary. | Novice think-aloud and source review. |
| CUR-04 | Is R7 (half note / quarter rest notation) needed in the first release? | Defer; core still teaches held and silent sounds perceptually. | Review after R6 testing. |
| CUR-05 | Does the braid engage without excessive switching? | Recommended path with strand switching after R1. | Observe first 5–10 novices. |
| CUR-06 | Does the capstone need to be required? | Optional integrated challenge; strand completion is independently reported. | Owner/product review. |
| CUR-07 | Are exact review intervals useful? | No fixed schedule in MVP. | Task-specific delayed-retrieval observations. |

**Current stop condition:** architecture is ready for review and representative lesson specification, not full production implementation. R1 revision and device/novice validation remain gates.
