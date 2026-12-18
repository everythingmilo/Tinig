# Tinig — Product Strategy Baseline

**Status:** Delegated product direction for preproduction; reversible pending learner validation.  
**Updated:** 2026-12-18

## Product thesis
Tinig helps complete beginners hear, understand, and use the building blocks of music through a guided, interactive web experience that connects listening with music theory.

## Primary learner
Self-directed absolute beginner or near-beginner who is curious about how music works and wants to develop listening skills without committing to learning an instrument first.

Secondary learners (school learners and beginner instrumentalists who lack theory foundations) remain welcome, but the first experience is not optimized around formal classroom management or instrument performance.

## Core learning promise
A learner should not only recognize a term or tap the correct answer. They should increasingly be able to:
1. Hear a simple rhythmic or tonal pattern.
2. Distinguish it from a contrasting pattern.
3. Represent it using a visual or notational model.
4. Recall or reconstruct it without seeing the answer.
5. Apply the same concept in a new example.

This is a proposed outcome model, not a claim of measured learning gains.

## MVP scope defaults

### In scope
- Guided beginner progression.
- Music theory and ear training taught together.
- Browser-generated audio; no physical instrument, microphone, or MIDI requirement.
- Virtual/touch-first response interactions (e.g., tap, choose, arrange, or build a pattern).
- Rhythm and tonal pattern foundations.
- Short, clear explanations and feedback that explains the musical distinction.
- Review of earlier concepts across sessions.
- Responsive web experience, with real-device testing on iOS Safari, Android Chrome, and desktop Chrome.
- Single-user portfolio-grade release; local progress persistence only if needed.

### Out of scope for first release
- Instrument technique or performance instruction.
- Microphone pitch detection, live singing evaluation, and physical instrument evaluation.
- MIDI hardware integration.
- Accounts, social features, leaderboards, classroom/teacher dashboards, community, and cross-device sync.
- Advanced harmony, composition suite, full notation editor, or comprehensive exam-prep curriculum.
- Claims of perfect pitch training or guaranteed learning outcomes.

## Instructional approach
Use a sound/pattern-first sequence, then connect to notation and terminology. Default learning loop:

**Listen → Notice → Compare → Respond → Name/Represent → Transfer → Review**

Provide enough explicit guidance for a novice to understand the task, but let learners discover audible differences before overloading them with terminology. Begin with focused practice; mix older concepts into review after initial familiarity. Use spaced retrieval rather than massed repetition alone.

The approach is informed by RS-01 but remains a design hypothesis to validate with novice learners.

## Competitive context and positioning hypothesis

The first official-source competitor review shows that Duolingo Music and Perfect Ear already combine several elements in Tinig's broad intended scope. Duolingo Music advertises beginner music literacy, rhythm, pitch, meter, intervals, listening, an on-screen keyboard, and song practice without requiring an owned instrument. Perfect Ear advertises guided courses spanning ear training, rhythm, theory, sight reading, singing, and custom drills. Tenuto, musictheory.net, and Teoria provide substantial theory and ear-training exercise libraries.

Therefore, Tinig must not claim to be the first or only product combining theory and ear training, gamified learning, or instrument-free access. A narrower **positioning hypothesis** to test is: Tinig helps absolute beginners understand what they hear by teaching one musical idea at a time through sound-first contrasts, progressively introduced visual representations, construction, and transfer in a coherent responsive web learning path. This is not a proven market gap. See `01_RESEARCH/workstreams/competitor-validation.md`.

## Product experience principles
- Guided, not overwhelming: always make the next useful action clear.
- Playful, not childish: original Tinig identity; Duolingo is a progression reference only.
- Audio is essential, not decorative: each abstract idea should be grounded in sound where appropriate.
- Mistakes teach: provide useful comparisons and next steps, not only red/green correctness.
- Mastery over grinding: progress reflects demonstrated understanding, not XP volume.
- Resume-friendly: make it easy to return after a break.
- Accessible: avoid relying on color or sound alone; provide visual equivalents and controls.

## MVP success criteria (to be operationalized)
A first-time novice should be able to complete the initial learning path without prior theory knowledge or external hardware, and demonstrate improved accuracy on a small set of rhythm and tonal pattern recognition/construction tasks between pre-check and post-check. The exact task set, threshold, and sample size must be defined before user testing.

## Risks and unknowns
- Learner segment and primary job need direct interviews.
- Sound-first sequence and lesson mechanics need prototype testing.
- Browser audio and timing reliability need device testing.
- Curriculum depth, notation conventions, solfege, and accessibility requirements need specification.
- The first release's learning efficacy is unknown until tested.

## Next step
Validate the R1 first-lesson prototype on real browsers/devices and with novice learners. Continue primary-source and competitor workflow verification before finalizing positioning, architecture, or the production stack.
