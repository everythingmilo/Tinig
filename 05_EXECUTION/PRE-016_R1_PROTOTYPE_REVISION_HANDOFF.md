# PRE-016 — Claude Handoff: Revise the R1 Prototype Only

**Project:** Tinig  
**Task:** PRE-016  
**Owner:** ChatGPT project orchestrator  
**Implementer:** Claude (bounded prototype task)  
**Status:** Owner-authorized for handoff on 2026-12-19; use this branch as the read-only source of truth for PRE-016  
**Branch / source of truth:** `everythingmilo/Tinig`, branch `curriculum/pre-014-reconciled-architecture` contains the revised R1 specification and canonical curriculum. Do not modify `main`.

## Objective

Revise the existing single-file R1 proof of concept so it conforms to `02_PRODUCT/FIRST_RHYTHM_LESSON_SPEC.md` and can be used for physical-device and five-person novice validation.

This is a **bounded prototype revision**, not the production app and not the full Tinig course. Keep the current native Web Audio direction unless a concrete blocker is demonstrated. No framework, account, backend, analytics, or production-stack decision is part of this task.

## Read first

1. `00_PROJECT_CONTROL/MASTER_CONTEXT.md`
2. `00_PROJECT_CONTROL/AGENT_RULES.md`
3. `00_PROJECT_CONTROL/ACTIVE_HANDOFF.md`
4. `00_PROJECT_CONTROL/DECISION_LOG.md`
5. `02_PRODUCT/CURRICULUM_ARCHITECTURE.md`
6. `02_PRODUCT/MVP_CURRICULUM_MAP.md`
7. `02_PRODUCT/FIRST_RHYTHM_LESSON_SPEC.md`
8. `06_QA_REVIEW/R1_REVISED_VALIDATION_PLAN.md`
9. `prototype/r1/index.html`
10. `prototype/r1/README.md`

## Known problems to fix

The current source was code-inspected (not browser-tested) and has these issues:
- Answer wording gives away the correct answer without listening.
- Answer controls are active before audio playback.
- The same fixed item can be retried until correct.
- Correct answer positions are fixed.
- The construction interaction cannot fail and is not checked against the sound.
- “Transfer” keeps the same tempo and pulse timbre.
- Pulse is louder/brighter and beat one is accented.
- Rhythm-layer events never coincide with beat onsets, teaching a false “between beats only” rule.
- Event count and onset order reveal which layer is the pulse.
- No meaningful visible playing state; audio failure uses a blocking alert.

## Required learner flow

1. Aural anchor: pulse alone, then pulse plus a rhythm layer. Do not reveal the answer legend before the first discrimination attempt.
2. Contrastive discovery: learner identifies what remains steady.
3. Reveal plain-language definitions for beat and rhythm after the initial attempt.
4. Guided recognition/discrimination with fresh examples.
5. Construction: build a four-beat pulse row from audio; add/select a rhythm layer whose events may occur on or between beats.
6. Fresh-example check: change timbre and tempo, plus rhythm density/onset relation.
7. Explanatory completion screen.

Do not add subdivision, note symbols, staff, solfège, note names, meter, or other curriculum lessons to R1.

## Audio requirements

- No autoplay; initialize/resume only from a user gesture.
- Schedule events against the Web Audio clock.
- No beat-one accent.
- Equalise pulse and rhythm-layer loudness; vary loudness only when deliberately breaking the loudness cue.
- Use a consistent comfortable timbre within an item; change timbre only for transfer.
- Vary rhythm-layer event count, onset order, and whether events land on or between beat onsets.
- Include patterns where rhythm sounds occur on beat onsets and patterns where some occur between them.
- Examples must be long enough to establish the beat; treat duration as a test variable.
- Provide Play/Replay/Stop/volume and a visible playing/finished/stopped/unavailable state.
- Audio errors must be inline, recoverable, and must not count as learner errors.
- No copyrighted melodies or external audio assets.

## Assessment and interaction requirements

- Response controls for audio-dependent items unlock only after full playback.
- Use a Check/Confirm step to avoid accidental taps.
- After a wrong first response, explain the feature and serve a fresh parallel item; do not repeat the same item for elimination.
- Randomise answer positions and balance same/different examples.
- Ensure prompt text, option wording, length, colour, and visual layout do not leak the answer.
- Construction must be genuinely wrong-able and checked against the target event list.
- No timing-graded tapping or latency score.
- Keep keyboard, mouse, and touch support; visible focus; screen-reader labels/status; reduced-motion handling; no colour-only meaning.
- Do not add local accounts, remote analytics, or a statistical mastery engine.

## Deliverables

Return:
1. Updated `prototype/r1/index.html`.
2. Updated `prototype/r1/README.md` describing what is implemented and what remains untested.
3. A concise implementation report mapped to each requirement in `R1_REVISED_VALIDATION_PLAN.md`.
4. A list of manual checks you actually performed, with browser/device/version. If you did not run a browser/device test, state that clearly.
5. Any unresolved questions or deviations.

Prefer one consolidated Markdown handoff plus the updated HTML file. Do not push to `main`, merge a PR, deploy, or claim tests that were not run. If you cannot run physical devices, leave the device matrix pending for the owner.

## Acceptance criteria

- The revised flow matches the R1 spec.
- The known answer leaks and audio cues are removed.
- The construction task can fail and is checked against the audio target.
- The fresh-example task meaningfully changes irrelevant surface features.
- Playback state and audio error recovery are clear.
- Keyboard, touch, and responsive behavior are preserved or improved.
- No new dependency or production architecture decision is introduced.
- The README and report clearly separate code-inspected, browser-tested, device-tested, and learner-validated claims.

## Stop condition

Stop after the R1 prototype revision and implementation handoff. Do not start R2/P1, the course engine, local mastery tracking, production architecture, or deployment.
