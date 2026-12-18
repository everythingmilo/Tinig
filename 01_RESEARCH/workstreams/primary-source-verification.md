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



### PS-008 — Sound-to-symbol pedagogy and its limits
- **FINDING:** McPherson and Gabrielsson (2002) review the debate about when notation should be introduced and argue that learners need meaningful musical knowledge to connect sounds to symbols. They also caution against neglecting reading fluency.
- **FINDING:** Ausman (2022) reviews a limited set of beginning-band studies and reports associations between sound-before-symbol strategies and selected rhythm, ear-playing, and sight-reading outcomes.
- **INTERPRETATION:** Start new concepts with audible/experiential anchors and connect notation to patterns learners can already hear or distinguish. Do not claim notation must always be delayed or sound-first is universally superior.
- **Sources:** McPherson & Gabrielsson (2002), “From Sound to Sign,” DOI: 10.1093/acprof:oso/9780195138108.003.0007; Ausman (2022), “Sound Before Symbol Strategies and Beginning Band Performance Skills,” Canadian Journal for New Scholars in Education, 13(2).
- **Confidence:** Moderate for sound-to-symbol as a design principle; low for universal superiority. Literature review and beginning-instrumental contexts, not a controlled instrument-free app trial.

### PS-009 — Standard notation can be non-intuitive to beginners
- **FINDING:** Tan, Wakefield, and Jeffries (2009; online 2008) surveyed 50 musically untrained college students and found common incorrect interpretations of notation features relating to notes, rests, duration, pitch, and spacing.
- **Product implication:** Teach notation conventions explicitly and assess what learners think symbols mean; do not assume the visual form is self-explanatory.
- **Source:** Psychology of Music 37(1), DOI: 10.1177/0305735608090845. **Confidence:** Moderate for the studied sample; broader population generalization limited.

### PS-010 — Integrated visual/auditory presentation
- **FINDING:** Owens and Sweller (2008) report experiments applying cognitive-load theory to music instruction; spatially integrating visual text and notation and coordinating auditory and visual information benefited learners under the studied conditions.
- **Product implication:** Keep related audio, notation, and explanation spatially/temporally connected; introduce only representations needed for the current objective.
- **Source:** Educational Psychology 28(1), 29–45, DOI: 10.1080/01443410701369146. **Confidence:** Moderate; context-specific experiments, not a mobile-app UI test.

### PS-011 — Pitch notation reading depends on constructing an aural image
- **FINDING:** Reifinger (2020) describes music reading as translating notation into sounds and presents sequential teaching activities for pitch notation/sight-singing.
- **Product implication:** Pitch instruction should connect visual representation to anticipated/heard sound, not stop at note-label matching.
- **Source:** General Music Today 33(3), 21–28, DOI: 10.1177/1048371319891419. **Confidence:** Moderate as pedagogical guidance; not a controlled comparison of app curriculum orders.

### PS-012 — Spaced learning in melody retention
- **FINDING:** Katz and Wiseheart (first published online 30 Dec 2025; 2026 issue) found better three-week recall for a learned four-phrase melody under spaced versus massed conditions among music students. The two spaced intervals tested did not differ.
- **Product implication:** Revisit musical material across sessions, but do not copy the study's intervals as a universal Tinig schedule.
- **Source:** Psychology of Music 54(6), DOI: 10.1177/03057356251401906. **Confidence:** Moderate for the melody-learning context; generalization to beginner ear-training tasks uncertain.

### PS-013 — Retrieval practice in music pedagogy
- **FINDING / INTERPRETATION:** Wellmann and Torres Skillicorn (2023) propose retrieval practice applications in jazz pedagogy, drawing on wider retrieval research. This is a pedagogical resource, not a controlled trial of Tinig's beginner tasks.
- **Product implication:** Include low-stakes recall, prediction, and reconstruction and assess them after a delay; distinguish these from immediate recognition.
- **Source:** Journal of Music Teacher Education 42(2), DOI: 10.1177/87551233221146282. **Confidence:** Moderate as an instructional recommendation; direct Tinig efficacy untested.


### PS-014 — Comprehensibility of alternative notation systems
- **FINDING:** Cheng et al. (2024) compared ten notation systems in an online experiment (213 valid responses). For short monophonic pitch/duration excerpts, Piano Roll notation had low perceived complexity and good discriminability; position was a strong visual variable. The authors caution that longer or more complex notation could yield different results.
- **Product implication:** Test a relative vertical pitch map as an early scaffold, not as a permanent replacement for staff notation.
- **Source:** Music & Science, DOI: 10.1177/20592043241292952. **Confidence:** Moderate for constrained visual-comprehension tasks; low for long-term transfer.

### PS-015 — Solfège system choice is pedagogically contextual
- **FINDING:** Frey-Clark (2017) reviews pitch systems and recommends selecting a prevalent system such as movable-do or scale-degree numbers. Kendüzler and Akkaş (2025) report a small randomized pilot (N=12) on a vocal-use-based solfège model, not a comparison of solfège naming systems.
- **Product implication:** Do not claim evidence selects a single best system for Tinig. Neutral relational language can support initial relative-pitch tasks; defer a formal system until tonal-function concepts require it.
- **Sources:** DOI: 10.1177/8755123316689812; DOI: 10.3389/feduc.2025.1637884. **Confidence:** Moderate for contextual distinction; low for Tinig-specific system choice.

### PS-016 — Graphic rhythm notation may scaffold standard notation
- **FINDING / CURRICULUM GUIDANCE:** Ireland's Primary School Curriculum: Music guidelines describe pulse/movement and graphic or stick notation before standard note values in parts of the progression.
- **Product implication:** Consider a beat-grid or simple graphic rhythm scaffold, then explicitly map to quarter/eighth-note symbols. This is curriculum guidance for children, not a comparative adult digital-learning trial.
- **Source:** Primary School Curriculum: Music, Guidelines for Teachers (Ireland, 2004), approaches/methodologies section. **Confidence:** Moderate as curriculum reference; limited transfer to Tinig.
