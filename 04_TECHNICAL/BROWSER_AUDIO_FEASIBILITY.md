# Browser Audio Feasibility — Initial Research

**Status:** Desk research complete; implementation and real-device verification pending  
**Updated:** 2026-12-18  
**Scope:** Web Audio for a touch-first beginner music-learning prototype

## Executive summary

**Recommendation:** Proceed with a small Web Audio API spike. Browser audio is a viable direction for prototyping, but it is not yet validated on Tinig's target devices. Design all playback around explicit user actions, resilient AudioContext lifecycle handling, short generated examples, and visible replay controls.

Do not claim iOS Safari or Android Chrome compatibility until tested on physical devices.

## Evidence reviewed

### Browser autoplay and user activation

- **FACT:** Browsers may block audible media and Web Audio playback that begins without a user request. MDN explicitly includes Web Audio API among the affected features. Source: https://developer.mozilla.org/en-US/docs/Web/Media/Guides/Autoplay
- **FACT:** MDN's Web Audio best-practices guidance recommends creating or resuming an AudioContext from a user gesture. Contexts may be suspended, running, or closed. Source: https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API/Best_practices
- **FACT:** Chrome's developer guidance says an AudioContext created before user interaction may start suspended and should be resumed after a click/tap. Source: https://developer.chrome.com/blog/autoplay/
- **FACT:** Apple's WebKit documentation states audio media types require a user gesture to begin playing. This is supporting platform context, not a complete specification of every Web Audio behavior in iOS Safari. Source: https://developer.apple.com/documentation/webkit/wkaudiovisualmediatypes/audio

### Audio API and scheduling

- **FACT:** Web Audio API is the browser-native low-level audio system; MDN recommends considering Tone.js when more advanced scheduling, synths, and musical abstractions are needed. Source: https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API/Best_practices
- **INTERPRETATION:** Tinig's first rhythm lesson needs only short, deterministic pulse/rhythm examples and replay. Start with native Web Audio API to avoid an unnecessary dependency. Reassess if tempo scheduling, sequencing, or synthesis complexity grows.

## Product and engineering implications

1. Do not play sound on page load or route entry.
2. First explicit Play example action must initialize or resume the AudioContext within the user gesture.
3. Handle AudioContext state and rejected playback promises; show a recoverable message and a clear retry control.
4. Provide play, replay, pause/stop, and visible playback state.
5. Use short generated percussive sounds with controlled loudness; avoid sudden high-amplitude transients.
6. Keep lesson correctness independent of tap latency in the first prototype. Evaluate pattern recognition/construction before rhythm-performance timing.
7. Do not require microphone, MIDI, physical instrument, or external audio assets.
8. Avoid background audio and cross-origin iframe playback in the first prototype.

## Feasibility spike — acceptance checklist

Implement a minimal page with:
- One explicit Enable sound / Play test button.
- One generated pulse pattern and one contrasting rhythm pattern.
- Replay and stop controls.
- Visible AudioContext state for development diagnostics (not necessarily exposed in production UI).
- Graceful handling of suspended/closed context and failed playback.
- No autoplay on load, navigation, or answer feedback.

Test on:
- iOS Safari on a physical iPhone/iPad.
- Android Chrome on a physical Android device.
- Desktop Chrome.

Record for each device/browser:
- OS and browser version.
- Whether first user gesture successfully starts audio.
- Whether replay works after navigation, screen lock/unlock, tab backgrounding, and returning to the page.
- Whether audio timing is stable enough for recognition tasks.
- Any clipping, unexpected loudness, or silent failures.
- Whether controls and feedback remain understandable with sound disabled.

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| Autoplay restrictions block initial playback | Initialize/resume only from explicit user gesture; provide retry |
| Context is interrupted or suspended | Listen for state changes and resume on next explicit play action |
| Mobile timing differs by device | Avoid latency-sensitive grading; test generated pattern playback on real devices |
| Synth timbre is harsh or fatiguing | Use soft, short percussive tones and normalize levels |
| Sound unavailable or muted | State clearly when listening is required; preserve visual instructions and controls |

## Decision

**DECISION — PROVISIONAL:** Use native Web Audio API for the first feasibility spike and first rhythm prototype. Do not adopt Tone.js until a concrete scheduling or synthesis requirement justifies it.

## Evidence limits

This is desk research, not a compatibility test. Browser policies and device behavior can vary with OS version, settings, power state, and embedding context. No physical iOS or Android test has been performed as of this update.
