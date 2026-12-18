# RS-03 — Beginner Needs & Positioning

**Status:** Provisional product hypothesis; not validated by primary user interviews.  
**Updated:** 2026-12-18  
**Owner:** ChatGPT / product research

## Executive decision

For the first release, target **self-directed absolute beginners and near-beginners who want to understand how music works and develop listening skills, without needing to commit to learning an instrument first**.

This is a strategic narrowing for product focus, not a claim that research has proven this is the largest or most underserved segment. Keep the product welcoming to school learners and beginner instrumentalists, but do not optimize the first experience around their specialist requirements.

## Evidence and confidence

### AN-01 — Novices benefit from guidance
- **Label:** FINDING
- **Evidence:** Leahy and Smith (2021) studied six adult instrumentalists. Learners with less playing experience tended toward low-to-moderate self-direction, and more direction was welcomed for technical difficulty or unfamiliar styles.
- **Source:** https://doi.org/10.1177/0255761421991596
- **Product implication:** Default to a clear guided path, explain what to do next, and make optional practice available without forcing learners to plan their own curriculum.
- **Confidence:** Low-to-moderate; small qualitative sample, adult instrumentalists, not online theory learners.

### AN-02 — Online music learning needs a structure and continuity story
- **Label:** FINDING
- **Evidence:** A 2024 study of adults' engagement in and after online music coaching reports that flexibility, regular/repetitive course structure, and learning community positively influenced engagement; lack of time and goals were potential explanations for non-continuance after coaching.
- **Source:** https://doi.org/10.1080/14613808.2024.2357375
- **Product implication:** Make sessions easy to resume, show a meaningful next step, and connect short practice to a longer learning goal. A community feature is not justified for the MVP by this finding.
- **Confidence:** Moderate for the studied online-coaching context; transfer to a solo self-paced app is uncertain.

### AN-03 — Self-motivated conceptual music learning has barriers
- **Label:** FINDING
- **Evidence:** Schmidt-Jones (2018) examined 11 adult online learners pursuing conceptual music learning and used activity theory to analyze barriers to successful independent learning.
- **Source:** https://doi.org/10.1080/14613808.2016.1249362
- **Product implication:** Treat unclear goals, unfamiliar terminology, lack of feedback, and difficulty choosing the next step as hypotheses to probe in interviews and usability tests, not as established universal pain points.
- **Confidence:** Low-to-moderate; small, context-specific qualitative work.

### AN-04 — Existing product categories suggest possible positioning, not demand
- **Label:** FINDING from supplied competitor analysis; requires validation
- **Evidence:** The supplied competitor report groups products into habit-first casual learning, instrument-first play-along, and reference/drill-first tools. It hypothesizes an opportunity between shallow microlearning and intimidating reference/drill tools.
- **Source input:** `01_RESEARCH/source_inputs/competitor_analysis_gamified_music_theory_learning_apps.md`
- **Product implication:** Test whether learners actually want a guided, instrument-optional path that connects listening and theory; competitor gaps alone do not establish willingness to use or pay.
- **Confidence:** Low until the underlying competitor claims are independently verified and learner demand is tested.

## Primary learner job (hypothesis)

“When I hear music, I want to understand what is happening and learn the basic language behind it. Teach me in a clear sequence, let me hear and try each idea, and help me remember it—without assuming I own an instrument or already know music theory.”

## Initial learner assumptions to test

- Has little or no formal theory knowledge.
- Is interested in music and curious about how it works.
- May be learning independently, outside a formal class.
- Wants a clear sequence and immediate feedback.
- Uses a phone, tablet, or laptop and may have limited uninterrupted time.
- May not own or want to use an instrument during learning.
- Is comfortable with basic web interaction but may not know musical vocabulary.

These are target-design assumptions, not demographic facts. No age, country, income, or willingness-to-pay profile is established.

## Jobs-to-be-done and barriers to test

| Job / desired progress | Potential barrier (hypothesis) | Product response to test |
|---|---|---|
| Understand what I hear | Concepts feel abstract without sound | Audio-first examples and A/B comparisons |
| Know where to begin | Too many disconnected topics | Guided beginner sequence |
| Connect sound to theory terms | Notation and terminology feel like a second language | Introduce terms after meaningful examples; visual mapping |
| Know whether I understand | Repeated quizzes can feel arbitrary | Explanatory feedback and new-context checks |
| Practice without an instrument | Existing exercises may assume performance input | Browser-generated sound and virtual interaction |
| Resume after a break | Progress can feel hard to recover | Clear next lesson and short review recap |

## Positioning hypothesis

**Tinig helps complete beginners hear, understand, and use the building blocks of music through guided, interactive lessons that connect listening with music theory.**

Avoid positioning around “learn music in X days,” “perfect pitch,” guaranteed outcomes, or replacing teachers/instrument lessons.

## Validation plan before public claims

1. Conduct 5–8 exploratory interviews with people who self-identify as beginners or near-beginners. Include a mix of self-taught learners, students, and people curious about music but not learning an instrument.
2. Ask about actual recent attempts to learn theory/ear training, where they got stuck, what they tried instead, and what success would look like. Do not lead with Tinig's proposed features.
3. Run a short prototype test with 5 novice participants. Observe whether they can understand the task, hear the distinction, respond, interpret feedback, and explain what they learned.
4. Record observed behavior separately from opinions and feature requests.
5. Revisit the target segment if evidence points toward school learners, instrumentalists, or another group with a clearer high-value need.

## Not supported yet

- Market size or segment prevalence.
- Demand, retention, willingness to pay, or conversion.
- That instrument-free is a decisive differentiator.
- That all beginners prefer gamification.
- That a community, social leaderboard, streak, or mascot is needed.
- That a Philippines-first curriculum or localization is required.

## Decision

Use the learner job and segment above as the default for MVP design. Keep it marked **provisional** until direct learner research is completed.
