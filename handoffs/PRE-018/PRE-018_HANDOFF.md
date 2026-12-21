# PRE-018 — R1 onset-order and item-type count-balance correction

**Priority:** P0  
**Status:** Ready for implementation  
**Base:** Owner-approved PRE-017 candidate (`index (2).html`, SHA-256 `cd128be714e07e3d…`)  
**Owner decision:** Approved on 2026-12-21  
**Implementation owner:** Claude  
**Independent reviewer:** ChatGPT  

## Objective

Correct the two remaining generator cues identified in PRE-017 without undoing any approved PRE-017 changes:

1. Remove the steady-sound-first/onset-order cue. Across repeated sessions, the steady pulse must not systematically start before the rhythm layer.
2. Balance the event-count relation independently for each identification item type (`D1`, `G1`, `G3`, `G4`, `T1`) across repeated sessions. A learner must not be able to infer the beat by learning that a particular item type always has one count relation.

This is a bounded correction to the R1 prototype. Do not redesign the lesson, change its learning objectives, or select a production stack.

## Source findings to address

The PRE-017 report records the following:

- `assignRelations()` balances five identification items only as a pooled set: two `pulseMore`, two `pulseFewer`, one `equal` per session.
- Item-type assignment is not balanced: `G1` and `G3` never receive `pulseFewer`; `G4` always receives `pulseFewer`. Reported `pulseMore`-means-correct rates were `D1 40.5%`, `G1 100%`, `G3 100%`, `G4 0%`, `T1 39.6%`.
- Among examples where one sound clearly starts first, the steady sound starts first 62% of the time.
- The current uploaded candidate still contains the onset-order mechanism: `rhythmOK()` rejects patterns unless a `rhythmFirst` example has a rhythm event at slot zero; `genRhythm()` forces slot zero; `genIdentify()` shifts the pulse phase when `firstOnset === 'rhythmFirst'`; and `screenG1()` explicitly passes `firstOnset: 'rhythmFirst'`.

Relevant source areas in the supplied PRE-017 HTML:

- `assignRelations()` around line 357.
- `rhythmOK()` / `genRhythm()` around lines 365–389.
- `makeSession()` around line 406.
- `genIdentify()` around line 419.
- `screenG1()` around line 778; other identification callers are `D1`, `G3`, `G4`, and `T1`.
- Session seed creation uses `newSeed()` for ordinary sessions and `?seed=N` for reproducible tests.

## Required implementation

### A. Onset-order correction

- Remove the special `firstOnset: 'rhythmFirst'` path from identification generation. No screen may force the rhythm layer to start before the pulse.
- Do not simply replace it with a fixed pulse-first default. That would exchange one cue for another.
- Counterbalance onset relationship across repeated sessions and independently by item type where feasible: `rhythm-first`, `pulse-first`, and `together` should all occur, with no item type systematically tied to one relationship.
- Preserve the distinction between onset order and beat-one overlap. Do not reintroduce any beat-one exclusion, special accent, or requirement that beat one be occupied/unoccupied.
- Preserve the existing rhythm constraints: the rhythm layer is not itself a steady pulse; no four evenly spaced events in a row; at least one event on a beat and one between beats; count relation is never relaxed.
- Record onset relationship in generated item features so automated tests can measure the actual rendered slot data, not merely intended assignments.

### B. Per-item-type event-count balance

- Replace pooled-only `assignRelations()` logic with a deterministic, reproducible counterbalancing strategy that gives each item type (`D1`, `G1`, `G3`, `G4`, `T1`) a fair distribution of all three relations across repeated sessions.
- `pulseMore`: rhythm layer has fewer events than pulse. `equal`: same number. `pulseFewer`: rhythm layer has more events.
- Do not hard-code G4 to `pulseFewer`, or hard-code any item type to exclude a relation.
- Do not stack item-specific conflicts as a workaround. Keep the existing pedagogical manipulations (G1 onset, G3 loudness, G4 busier concept) intact as item framing, while ensuring count relation itself does not become a reliable answer key.
- State clearly whether balancing is exact within a defined cycle or statistical across independent random seeds. Prefer exact deterministic counterbalancing over a documented cycle if it can be implemented without persistent user data. If strict exact balance is impossible with stateless random sessions, document the limitation and implement a robust seeded distribution with tests over a large seed range; do not claim exact balance.
- Preserve fresh-example retries: retries for one item should keep that item's assigned relation and onset-order assignment.

## Test requirements

Return runnable tests/scripts and machine-readable or readable logs. At minimum:

1. **Seed stress test:** run at least 10,000 deterministic seeds through the real lesson screens and all five identification item types. Zero generation errors and zero validation violations.
2. **Per-item-type count balance:** report counts and percentages for `pulseMore`, `equal`, and `pulseFewer` separately for D1, G1, G3, G4, and T1. No type should be locked to a relation. Include a chi-square or equivalent descriptive deviation check if useful, but show raw counts.
3. **Onset-order balance:** report `rhythm-first`, `pulse-first`, and `together` separately for each item type and pooled. Verify no item type has a forced relationship. Check both assigned and realised relationships.
4. **Retry invariance:** demonstrate that retry examples for the same item type retain the assigned relation and onset assignment, while still generating fresh patterns.
5. **Regression:** preserve PRE-017's first-beat inclusion/overlap correction, four-beat dashed-space layout, Build A “other sound” instruction, transfer tempo comparison fix, repair-item beat-one correction, and minimum 24px between-beat spaces at 320px.
6. **Existing checks:** rerun walkthroughs, 320/360/390/768/1280 responsive checks, keyboard/reduced-motion checks, axe-core, and generator validation. Keep claims limited to what the tests actually exercise.
7. **Source audit:** ensure no remaining special-case code or screen call can force steady-first or rhythm-first onset. Confirm no item type is hard-coded to one event-count relation.

## Acceptance criteria

- No deterministic relationship between item type and event-count relation.
- No deterministic relationship between item type and onset relationship.
- Across 10,000 seeds, each item type shows a reasonably even distribution of all three count relations and all three onset relationships; publish raw counts and explain any deviations.
- The steady pulse is not the first sound in approximately 62% of cases due to generator bias. The target is balanced/counterbalanced onset relationships, not a requirement that every individual session contain every relationship.
- All PRE-017 regressions pass.
- No new generation errors, invalid items, console errors, or responsive overflow.
- Report clearly identifies what remains untested: physical devices, real listening, screen readers, and novice learners unless actually completed.

## Deliverables

Return all of the following:

1. Corrected `index.html` candidate.
2. Updated README with exact changes, known limitations, and how to run tests.
3. PRE-018 implementation report with source hash, test environment, raw per-item-type distributions, test results, and any incomplete checks.
4. Runnable test scripts and logs/evidence as a separate folder/archive for review. Do not add the evidence folder to the GitHub repo unless the owner separately approves.
5. Short handoff summary listing changed functions, key decisions, known residual risks, and exact commands to reproduce results.

## Scope and repository rules

- Work from the supplied PRE-017 candidate, not the older PRE-016 preview.
- Preserve all owner-approved PRE-017 changes.
- Do **not** commit, push, merge, deploy, or replace the published prototype.
- Do **not** modify PR #1.
- Do **not** add evidence files to the repository without owner approval.
- Do not make unrelated visual, copy, audio, architecture, or stack changes.
- If an acceptance criterion cannot be met, report it explicitly instead of silently weakening the criterion.

## Return checklist

- [ ] Corrected HTML candidate
- [ ] Updated README
- [ ] PRE-018 report
- [ ] Test scripts and logs/evidence
- [ ] Source SHA-256
- [ ] Raw count-relation distribution per item type
- [ ] Raw onset-order distribution per item type
- [ ] Regression results
- [ ] No GitHub/repo/deployment actions taken