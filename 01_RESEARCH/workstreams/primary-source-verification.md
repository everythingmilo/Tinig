# Primary-Source Verification — Initial Pass

**Updated:** 2026-12-18  
**Status:** Partial verification; not a full audit of RES-002/003/004

## Findings

### PS-001 — Web Audio autoplay and user control

- **FACT:** MDN states that Web Audio API playback can be subject to autoplay blocking when started outside user input; browsers generally require a user gesture for audible playback.
- **FACT:** MDN recommends creating or resuming an AudioContext in response to a user gesture and describes the context states suspended, running, and closed.
- **FACT:** MDN recommends user controls such as play/stop and volume/mute for pages containing audio.
- **Product implication:** R1 must not autoplay. Playback must be explicitly requested, replayable, and stoppable. Handle suspended contexts.
- **Source:** MDN, “Web Audio API best practices,” https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API/Best_practices (accessed 2026-12-18).
- **Source:** MDN, “Autoplay guide for media and Web Audio APIs,” https://developer.mozilla.org/en-US/docs/Web/Media/Guides/Autoplay (accessed 2026-12-18).
- **Confidence:** High for general browser guidance.
- **Limit:** MDN guidance does not establish behavior on every specific device/OS/browser version. Physical device testing remains required.

### PS-002 — Web Audio API capability and implementation choice

- **FACT:** MDN describes AudioContext as the core object for creating and managing a Web Audio processing graph and recommends reusing a single context rather than repeatedly creating new ones.
- **FACT:** MDN describes Tone.js as a higher-level option for advanced scheduling, synths, effects, and musical abstractions.
- **INTERPRETATION:** R1's current generated examples are simple enough to prototype with native Web Audio API. A production dependency decision should wait until sequencing requirements are clearer.
- **Source:** MDN, “AudioContext,” https://developer.mozilla.org/en-US/docs/Web/API/AudioContext (accessed 2026-12-18).
- **Source:** MDN, “Web Audio API best practices,” https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API/Best_practices (accessed 2026-12-18).
- **Confidence:** High for API description; medium for the product-specific simplicity judgment.
- **Limit:** No performance, latency, or device compatibility test has been performed.

### PS-003 — Duolingo guided path and embedded review

- **FACT (company description):** Duolingo's 2022 home-screen redesign describes a guided path, smaller units, interspersed concepts, and practice built into the path.
- **INTERPRETATION:** Tinig can borrow the broad interaction principle of reducing “what next?” decisions and placing review inside progression.
- **Source:** Duolingo, “The Science Behind Duolingo's Home Screen Redesign,” https://blog.duolingo.com/new-duolingo-home-screen-design/ (published 2022; accessed 2026-12-18).
- **Confidence:** High that this describes the 2022 redesign.
- **Limit:** This is a company-authored explanation of Duolingo's product, not independent evidence that the same design will work for music learning. It does not verify every current Duolingo feature or the current Duolingo Music experience.

### PS-004 — Audiation concept

- **FACT (framework description):** The Gordon Institute for Music Learning describes audiation as hearing and comprehending music when the sound is no longer or may never have been physically present; it distinguishes audiation from immediate aural perception.
- **INTERPRETATION:** This supports treating musical listening as active comprehension rather than passive exposure.
- **Source:** Gordon Institute for Music Learning, “Audiation,” https://giml.org/mlt/audiation/ (accessed 2026-12-18).
- **Confidence:** High as a description of the framework's own terminology.
- **Limit:** The source does not independently prove that the exact R1 lesson order or interface produces learning gains. Do not use it as proof that all music theory should always be taught sound-before-symbol.

## What this pass does not verify

- Every feature or claim in RES-002, including adaptive algorithms, retention effects, and current Duolingo Music behavior.
- Every learning-science claim or numerical recommendation in RES-003.
- Competitor pricing, current feature availability, or comparative learning outcomes in RES-004.
- Tinig's learner assumptions or lesson efficacy.
- Browser compatibility on physical iOS or Android devices.

## Next research tasks

1. Audit the highest-impact RES-002 claims against Duolingo primary documentation and research papers.
2. Verify pedagogical and cognitive-science claims in RES-003 against original papers or authoritative framework sources.
3. Validate competitor feature claims using official product documentation and current hands-on checks where possible.
4. Keep all product implications labeled as interpretations or recommendations until learner tests support them.

### PS-005 — Half-Life Regression (HLR) and spaced repetition

- **FACT:** Settles and Meeder (ACL 2016) introduce Half-Life Regression for predicting recall of language-learning items using Duolingo learner data. The paper reports improved recall prediction versus baselines and a 12% improvement in daily learner engagement in an operational study.
- **INTERPRETATION:** This supports the feasibility of data-informed spaced practice in a language-learning product. It does not validate applying the same model or feature-level half-life tracking to music concepts.
- **Product implication:** Tinig should begin with a simple, transparent review schedule or rule-based due-review mechanism only after the lesson sequence is validated. Do not implement HLR or claim optimized review timing in the MVP.
- **Source:** Settles, B. & Meeder, B. (2016), “A Trainable Spaced Repetition Model for Language Learning,” Proceedings of ACL, https://aclanthology.org/P16-1174/ (accessed 2026-12-18).
- **Confidence:** High for the paper's reported language-learning model and results.
- **Limit:** Domain is second-language vocabulary/learning, not music theory or ear training. Engagement is not equivalent to demonstrated music learning efficacy.

### PS-006 — Retrieval practice / testing effect

- **FACT:** Roediger and Karpicke (2006) found that retrieval testing improved delayed retention of prose passages relative to repeated study in their experiments; repeated study performed better on the immediate 5-minute test.
- **INTERPRETATION:** This supports including recall tasks rather than relying exclusively on re-exposure or recognition. It does not establish the optimal number, format, or timing of retrieval prompts for music learning.
- **Product implication:** Preserve the recall/construction and novel-transfer checks in R1, but validate their difficulty and usefulness with novice learners.
- **Source:** Roediger, H. L. & Karpicke, J. D. (2006), “Test-Enhanced Learning: Taking Memory Tests Improves Long-Term Retention,” Psychological Science 17(3), 249–255, https://pubmed.ncbi.nlm.nih.gov/16507066/ (accessed 2026-12-18).
- **Confidence:** High for the reported experiments.
- **Limit:** The tested material was prose passages, not musical listening or rhythm concepts.

### PS-007 — Spacing and interleaving

- **FACT:** Rohrer and Taylor (2007) report that spaced and mixed practice improved delayed mathematics problem-solving performance relative to massed and blocked practice in their experiments.
- **INTERPRETATION:** This is useful adjacent-domain evidence for revisiting concepts over time and eventually mixing related concepts to strengthen discrimination.
- **Product implication:** Consider interleaving beat/rhythm concepts only after each has been introduced clearly; do not introduce confusing mixed practice before learners understand the categories.
- **Source:** Rohrer, D. & Taylor, K. (2007), “The Shuffling of Mathematics Problems Improves Learning,” Instructional Science 35, 481–498, https://doi.org/10.1007/s11251-007-9015-8 (accessed 2026-12-18).
- **Confidence:** High for the reported mathematics experiments.
- **Limit:** Transfer from mathematics problem-solving to music learning is an inference, not direct evidence.

