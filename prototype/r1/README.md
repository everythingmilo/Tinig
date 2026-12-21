# R1 Prototype — Beat and Rhythm (PRE-016 review build)

A single-file, dependency-free prototype of Tinig's first rhythm lesson. This is the revised PRE-016 candidate returned for independent review, published at the stable preview path:

**Preview:** https://everythingmilo.github.io/Tinig/prototype/r1/

## Status

**Ready for physical-device checks and novice sessions. Not yet device-tested or learner-validated.** The implementer reports automated checks in headless Chromium 159, including end-to-end walkthroughs, failure/interruption/keyboard checks, generator stress tests, and responsive checks. These results do not establish that the audio sounds correct or comfortable on real speakers, headphones, iOS Safari, or Android Chrome. Nobody has listened to this build as part of the reported test process.

This is a prototype for validation, not the finished app, and it does not select a production stack.

## Open locally

Open `index.html` in a current browser. For the most reliable Web Audio behaviour, serve the folder statically (for example `python3 -m http.server`) rather than opening a `file://` URL. There is no build step, no external asset, no storage, and no network dependency. Audio is synthesised in the browser.

Optional URL parameters:

| Parameter | Effect |
|---|---|
| `?seed=N` | Reproducible examples. Without it, each session is random. |
| `?beats=4..16` | Length of discrimination examples (default 8). |
| `?passes=1..3` | Number of repeats for the four-beat build clip (default 2). |
| `?debug=1` | Facilitator panel, in-memory response log, simulated audio failure, and scripted test hooks. Off by default; answer key is not shown. |

## Learner flow

1. Listen: pulse alone, then pulse with another sound; no answer legend.
2. Spot what stays steady: first discrimination attempt before the terms beat and rhythm appear.
3. Names: plain-language definitions and solo playback.
4. Practice: identify the beat across fresh examples and varied cues.
5. Build: mark the beat on an unlabelled time row and choose a rhythm-layer pattern.
6. New example: new sounds and a different speed; identify the beat and repair a rhythm row.
7. Complete: explanatory summary, not a mastery claim.

Audio-dependent controls remain locked until full playback. The learner selects and checks; a wrong first response gets an explanation and a fresh parallel item. Replay is free.

## Manual validation still required

- [ ] iOS Safari: record device, OS and browser version; check playback, interruption/recovery, volume and touch comfort.
- [ ] Android Chrome: record device, OS and browser version; check playback, interruption/recovery, volume and touch comfort.
- [ ] Desktop Chrome: record OS and browser version; check keyboard flow, playback and responsive layout.
- [ ] Screen-reader checks with VoiceOver, TalkBack and/or NVDA.
- [ ] Five beginner sessions using the R1 revised validation plan; record completion, confusion and comprehension.
- [ ] Listen on real phone speakers and headphones; judge audibility, comfort, balance and timbre by ear.

Do not describe the prototype as device-tested or learner-validated until those checks have actually been performed.

## Technical note

Native Web Audio API is a provisional choice for this spike only. It does not approve a production stack. There are no accounts, analytics, remote data collection, or persistent learner records.
