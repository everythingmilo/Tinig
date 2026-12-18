# R1 Prototype — Find the Steady Beat

A single-file, responsive proof of concept for Tinig's first rhythm lesson.

## Open the prototype

Open `index.html` in a modern browser. For the most reliable Web Audio behavior, serve this folder from a local static server rather than opening a file URL directly.

## What is implemented

- Aural hook: steady pulse and pulse-plus-rhythm examples generated with the Web Audio API.
- Contrastive recognition: identify which layer stays steady.
- Construction: place four beat markers, then select a rhythm layer with sounds between beats.
- Transfer: identify the pulse in a new pattern.
- Feedback, replay, progress indication, keyboard-focus styling, responsive layout, and reduced-motion accommodation.
- No autoplay; audio begins only after a learner presses a play control.

## Current limitations

- This is a low-fidelity instructional prototype, not the final visual identity or production architecture.
- Audio is generated from simple oscillator tones; timbre and loudness need refinement.
- No persistent learner progress, analytics, account, or server.
- No real-device compatibility test has been performed.
- The construction task tests visual pattern understanding, not real-time tapping accuracy.
- The lesson content and examples have not been validated with novice learners.

## Manual smoke test

1. Load the page. Confirm no sound starts automatically.
2. Adjust the volume slider before playback, then press **Play pulse** and **Play both**. Confirm the chosen level is applied and the patterns are audible and distinct.
3. Press **Stop audio** during playback. Confirm scheduled sounds stop. Change the volume while audio is active and confirm the level changes.
4. Press **I'm ready**, choose the steady pulse, and confirm explanatory feedback appears.
5. Select all four beat markers and continue.
6. Select the rhythm layer with extra sounds between beats and continue.
7. Play the new pattern, identify the steady pulse, and finish.
8. Replay the lesson.
9. Repeat at narrow mobile width and with keyboard navigation.

Record browser, OS/device, outcome, and any issue in `../../06_QA_REVIEW/R1_PROTOTYPE_TEST_PLAN.md`.

## Technical note

Native Web Audio API is a provisional choice for this spike only. It does not approve a production stack. See `../../04_TECHNICAL/BROWSER_AUDIO_FEASIBILITY.md`.
