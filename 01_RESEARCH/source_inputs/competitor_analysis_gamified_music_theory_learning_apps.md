# Assignment C: Competitor Analysis

**Document ID:** `RES-004`  
**File Path:** `01_RESEARCH/competitor-analysis.md`  
**Access Date:** December 18, 2026  
**Cross-Reference:** Builds upon `RES-001` (`music_theory_app_research.md`), `RES-002` (`01_RESEARCH/duolingo-product-analysis.md`), and `RES-003` (`01_RESEARCH/music-learning-pedagogy.md`).  
**Audience:** Product Manager, Curriculum Designer, UX/UI Designer, Software Architect  

**Epistemic Labeling Key:**
* **`[VERIFIED FACT]`** — Documented in official product sites, help centers, App Store release notes, or exercise listings.
* **`[INTERPRETATION]`** — Analytical synthesis comparing actual product mechanics and learner trade-offs.
* **`[RECOMMENDATION]`** — Actionable product opportunity for our application (non-binding).

---

## 1. Executive Summary

Across the six analyzed platforms, no single product bridges **habit-forming micro-learning**, **real-time auditory/construction feedback**, and **deep music theory literacy**. Instead, the market fractures into three distinct silos:
1. **Habit-First Casual Apps:** *Duolingo Music* (high retention/gamification, low theory ceiling, no physical instrument required).
2. **Instrument-First Play-Along Apps:** *Simply Piano* and *Yousician* (strong real-time microphone/MIDI feedback and motivation, light on explicit music theory and harmony).
3. **Reference & Drill-First Tools:** *Tenuto*, *musictheory.net*, and *Teoria* (unmatched customization and academic theory depth up to Neapolitan chords and 12-tone matrices, but minimal gamification, no guided habit loop, and sparse visual polish).

---

## 2. Competitor Feature Comparison Matrix

| Dimension | Duolingo Music | Simply Piano | Yousician | Tenuto (iOS/iPadOS) | musictheory.net (Web) | Teoria (Web) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Core Purpose** | Bite-sized music literacy & basic touch-piano songs | Guided piano playing via song-first courses | Gamified multi-instrument play-along (guitar, bass, piano, ukulele, vocals) | Offline mobile drills & calculators for theory/ear training | Free web-based animated lessons & drills | Comprehensive web theory, ear training, dictation & jazz/analysis drills |
| **Instrument Required?** | No (touch-screen piano & tap UI) | Yes (acoustic via mic, or MIDI keyboard); secondary touch courses exist | Yes (real instrument via mic or MIDI) | No (touch screen; optional MIDI input supported) | No (mouse/keyboard/touch web UI) | No (mouse/keyboard/touch; MIDI supported for Grand Staff Reading) |
| **Progression Model** | Linear guided path with mini-units, Review, Legendary nodes | Unlocked sequential courses branching into *Soloist* and *Chords* paths | Structured linear instrument levels + open song library | Non-linear; user selects any of 24 exercises or customizes filters | Non-linear; 39 sequential lessons & standalone exercises | Non-linear; open directory + predefined difficulty levels & Favorites |
| **Exercise Types** | Note/rhythm tap, touch piano, song assembly, basic ear discrimination | Scrolling staff note-reading, chords, warm-ups, printable sheet music | Scrolling rhythm-game tracks, chord changes, timing/accuracy scoring | Staff/keyboard/fretboard ID & construction; 5 ear trainers; 6 calculators | Same core staff/keyboard/fretboard ID, construction & ear training as Tenuto | ID, construction, melodic/rhythmic/2–4 voice dictation, sight-singing, jazz/harmonic analysis |
| **Feedback Mechanism** | Instant right/wrong audio + Smart Tips; hearts/energy friction (free tier) | **3-state color feedback:** Blue (correct, no hint), Yellow (correct after hint), Red (wrong) | Real-time mic/MIDI hit detection (early/late/missed notes) & star score | Instant right/wrong; Challenge Mode timer/question limits; Reveal Answer | Instant right/wrong; permanent link / verification codes for teachers | Instant check, optional "Retry in case of error", 30-day practice graphs & score saving |
| **Gamification** | Streaks, Streak Freeze, XP, Boosts, Weekly Leagues, Daily Quests | Star completion, song unlocks, guided milestone cards | Streaks, scores, leaderboards, level badges, weekly challenges | Challenge Mode (time/question limit, personal high score) | None (pure utility) | Minimal (30-day minutes chart vs. 10-min goal line; saved scores) |
| **Personalization** | Adaptive spaced repetition (HLR / Birdbrain) | Generates warm-ups/exercises around stuck skills; Soloist vs. Chords fork | Practice tempo slowdown; instrument selection | **Extreme:** Note filters, clefs, accidentals, ledger lines, note values (`v5.0.1`), distance limits | Same deep filter customization + shareable custom URLs | **Extreme:** Filter specific chords, inversions, open/closed voicings, modes, clefs, retry rules |
| **Accessibility & Platform** | iOS, Android; phone-only, no external hardware needed | iOS/Android mobile & tablet (no desktop web app); quiet room needed for mic | iOS, Android, Desktop; mic/MIDI; noisy rooms cause false negatives | iOS/iPadOS offline; **Dark Mode** (`v5.0`, dims white notation/keys); MIDI Auto-Lock fix | Free web desktop/mobile; zero signup required; high-contrast clean UI | Free web desktop/mobile; multilingual UI; audio/notation drills |
| **Monetization** | Freemium + Super Duolingo; pop songs gated (3 plays, 30s max free) | Free tier + subscription (~$169.90/yr US as of Sept 2026); Duo/Family plans | Freemium (short daily free time cap) + subscription | One-time paid app (App Store) | **100% Free** (companion paid apps: *Tenuto* & *Theory Lessons*) | Free web access (optional account for score saving) |
| **Primary Sources** | [Duolingo Blog (Oct 2023)](https://blog.duolingo.com/music-course/), [Aug 2024](https://blog.duolingo.com/popular-songs-music-course/) | [Macaron Review (Nov 2026)](https://macaron.im/playbook/reviews/simply-piano-review), [Agent-Finder (Sept 2026)](https://agent-finder.co/reviews/simply-piano), [PianoDreamers (May 2025)](https://www.pianodreamers.com/simply-piano-review/) | [Guitar Start Guide (June 2026)](https://www.guitarstartguide.com/yousician-review/), [Reddit r/guitarlessons](https://www.reddit.com/r/guitarlessons/comments/q7w2bk/is_yousician_a_good_app_to_pay_for/) | [musictheory.net/products/tenuto](https://www.musictheory.net/products/tenuto), [Apple App Store `id459313476`](https://apps.apple.com/ph/app/tenuto/id459313476) | [musictheory.net/lessons](https://www.musictheory.net/lessons), [musictheory.net/exercises](https://www.musictheory.net/exercises) | [teoria.com/en/exercises](https://www.teoria.com/en/exercises/), [teoria.com/en/exercises/se.php](https://www.teoria.com/en/exercises/se.php), [c3e.php](https://www.teoria.com/en/exercises/c3e.php) |

---

## 3. Curriculum Depth Comparison

| Theory & Skill Domain | Duolingo Music | Simply Piano | Yousician | Tenuto / musictheory.net | Teoria |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Rhythm & Meter** | Basic pulse, note values, rhythm tapping | Basic-to-intermediate reading within songs | Strong scrolling rhythm timing drills | Covered in *musictheory.net* lessons; note values in staff exercises (`Tenuto v5.0.1`) | Rhythmic reading + **Rhythmic Dictation** (including patterns) |
| **Staff Reading & Clefs** | Treble clef basics, keyboard mapping | Treble & bass clef reading + printable sheet music | Instrument tabs & basic staff notation | Treble, bass, alto, tenor clefs + ledger lines | Clefs, key signatures, **Grand Staff MIDI reading**, transposing instruments |
| **Intervals** | Basic high/low & early intervals | Practical only (minimal explicit naming) | Light (focused on shapes/tabs) | Full generic/specific, inversion, ID, construction & ear training | ID, inversion, construction, ear training & **sight-singing** |
| **Scales & Keys** | Foundational keys/patterns | Major/minor scales in Soloist path | Pentatonic/basic scales in songs | Major, 3 minors, scale degrees, key sig calculation | Major/minor + **21+ modes** (Dorian, Lydian dominant, Messiaen modes, Bebop, Pentatonic) |
| **Chords & Harmony** | Very basic chord intro | *Chords* track, 12-bar blues, Jazz Chords I & II | Open/barre chords by shape | Triads, 7ths, inversions, Roman numerals, diatonic chords, **Neapolitan chords** | Triads, 7ths, extended chords, inversions, open/closed, **Secondary/Augmented 6th/Neapolitan**, jazz progressions |
| **Dictation & Analysis** | None | None | None | Written song analyses (*O Canada, Auld Lang Syne, Moonlight Sonata*) | **Melodic, 2-voice, 4-voice & harmonic progression dictation**; 12-tone matrix |

---

## 4. Per-Application Strengths & Weaknesses

### Duolingo Music
* **Strengths:** Lowest onboarding friction on the market; no instrument needed; best-in-class habit loops (streaks, leagues, quests); licensed pop songs integrated into the learning path.
* **Weaknesses:** Shallow theory ceiling; lacks advanced harmony, inversions, dictation, and deep ear training; punitive free-tier song/heart gating.

### Simply Piano
* **Strengths:** Clear, honest **Blue/Yellow/Red** note-state feedback distinguishing independent reading from hint-assisted success; dual *Soloist* vs. *Chords* tracks; printable sheet music for offline transfer; works with acoustic pianos via mic.
* **Weaknesses:** Requires physical instrument for core value; no desktop/web app; mic struggles in noisy rooms; light on explicit music theory terminology and harmonic analysis; high annual cost (~$169.90/yr).

### Yousician
* **Strengths:** Multi-instrument breadth in one subscription; scrolling rhythm-game format excels at building real-time timing and muscle memory.
* **Weaknesses:** Encourages mechanical score-chasing over expressive musicality; mic chord detection produces false negatives; explains *what* to play more than *why* it works theoretically; restrictive daily free-tier time limit.

### Tenuto (iOS/iPadOS)
* **Strengths:** Unrivaled granular customization (note filters, ledger lines, accidentals, note values); offline reliability; teacher progress reports; **Dark Mode** (`v5.0`) that dims harsh white staff backgrounds; one-time purchase.
* **Weaknesses:** iOS/iPadOS only (no Android or web sync); zero guided curriculum path or spaced repetition; no gamified habit loop to retain self-directed beginners.

### musictheory.net (Web)
* **Strengths:** 100% free, zero signup, instant web access; crystal-clear 39 animated lessons reaching Neapolitan chords and classical analyses; shareable custom exercise URLs & verification codes for classrooms.
* **Weaknesses:** Passive lesson slides (low retrieval practice inside lessons); no persistent user progress, streaks, or adaptive scheduling.

### Teoria (Web)
* **Strengths:** Deepest academic & jazz breadth of any free platform (dictation up to 4 voices, sight-singing, Messiaen/bebop modes, secondary dominants, augmented 6ths, 12-tone matrices); 30-day practice time vs. 10-min goal graph.
* **Weaknesses:** Dated UI and dense menus overwhelm beginners; no guided path telling novices where to start; minimal mobile polish compared to native apps.

---

## 5. Features Worth Adapting (`[RECOMMENDATION]`)

1. **Simply Piano's Blue / Yellow / Red Hint-Aware Feedback:** Distinguish *Correct without Hint* (Blue) from *Correct after Hint* (Yellow) and *Incorrect* (Red). Only increase an item's HLR spaced-repetition half-life (`RES-002`) on **Blue** (unassisted) mastery.
2. **Tenuto's Granular Exercise Filters & Dark Mode Notation:** Offer an optional "Custom Drill" sandbox allowing intermediate learners to filter clefs, accidentals, note values, and intervals—and ship **Dark Mode notation dimming** (`Tenuto v5.0`) from Day 1.
3. **Teoria's Practice Consistency Visual:** Supplement raw streak counts with a simple **30-day rolling daily-minutes chart** against a modest 5–10 minute target line (less punitive than streak-only loss aversion).
4. **musictheory.net's Shareable Exercise Links:** Allow teachers, mentors, or peers to generate a URL pointing directly to a customized drill (e.g., *Bass Clef Minor Triads*).
5. **Duolingo's Guided Mini-Units & Implicit-First Entry:** Keep the default experience linear, bite-sized, and hardware-free so beginners never stall in menu paralysis.

---

## 6. Unaddressed Learner Needs & Product Opportunities

* **Opportunity 1 — The "Middle Gap" (Post-Beginner Theory):** Learners outgrow Duolingo Music within weeks but bounce off Teoria/Tenuto's cold drill menus. A guided path that smoothly scales from *steady beat* to *intervals, Roman numeral progressions, melodic dictation, and constrained composition* fills a clear gap.
* **Opportunity 2 — Theory *with* Explanation on Error:** Unlike Yousician/Tenuto (which flag red or early/late without diagnosing *why*), pairing **dual auditory replay** (user's mistake vs. target) with a 1-sentence **Smart Tip** directly accelerates understanding.
* **Opportunity 3 — Instrument-Free Depth:** Both Simply Piano and Yousician require physical instruments and quiet rooms. High-craft touch-keyboard, DAW-style rhythm grids, and optional MIDI input deliver full theory & ear-training mastery anywhere (commutes, headphones) without mic misfires.
* **Opportunity 4 — True Cross-Platform Equity:** Tenuto locks out Android/web users; Simply Piano lacks a desktop web app. A web-first or cross-platform architecture with Dark Mode eliminates platform friction.

---

## 7. Research Limitations

* **No Live Device Testing:** Microphone pitch-detection latency and chord-recognition accuracy for Simply Piano and Yousician were synthesized from documented help centers, independent 2025–2026 reviews, and user reports rather than controlled acoustic lab testing.
* **Dynamic Pricing:** Yousician's public pricing page returned 404 in October 2026 ([Guitar Start Guide](https://www.guitarstartguide.com/yousician-review/)), so subscription prices reflect app-store snapshots that vary by region and billing tier.
* **Undocumented Retention Metrics:** Private retention curves (Day-7 / Day-30) and internal recommendation algorithms for Simply Piano and Yousician are proprietary and unavailable for direct comparison.