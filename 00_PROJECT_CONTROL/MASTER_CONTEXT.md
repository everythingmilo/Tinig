# Tinig — Master Context

## Purpose
Create a beginner-friendly web learning experience for music theory and ear training. Make musical literacy approachable through guided, playful, interactive learning while developing actual understanding—not merely rewarding repeated tapping.

## Approved owner direction
- Project/repository: Tinig.
- Audience: beginners.
- Domains: music theory + ear training.
- Platform: responsive web.
- Experience reference: Duolingo-inspired guided progression; original identity/assets only.
- Input: touch-first, with mouse/keyboard support.
- Ambition: personal / portfolio-grade.

## Delegated decision authority
The owner delegated routine preproduction/product decisions to the ChatGPT project orchestrator and asked for milestone updates rather than approval of every intermediate choice. Make coherent, reversible decisions and record rationale/evidence. This does not authorize spending, public commitments/releases, account creation, disclosure of private information, or irreversible actions. The owner may override delegated defaults.

## Current delegated product defaults
- Primary learner: self-directed absolute beginner / near-beginner curious about understanding music and developing listening skills, without an instrument-learning commitment.
- MVP: theory + ear training; exclude instrument-performance instruction.
- No physical instrument, microphone, or MIDI requirement. Browser-generated audio and virtual response controls are proposed; target-device feasibility remains to be tested.
- Minimum learning outcome: hear, distinguish, represent, and reconstruct simple rhythmic and tonal patterns; connect sound to a bounded rhythm-notation vocabulary and relative pitch map.
- Instruction: sound/pattern first, guided discrimination, construction/retrieval, fresh-example transfer, and low-friction review.
- Curriculum architecture: 13 core lessons in a braided rhythm/pitch sequence; integrated capstone is optional; see `02_PRODUCT/CURRICULUM_ARCHITECTURE.md` and `02_PRODUCT/MVP_CURRICULUM_MAP.md`.
- MVP does not include standard pitch staff notation, clefs, note names, solfège, meter/time signatures, harmony, timing-graded tapping, or a statistical mastery engine.
- Single-user portfolio-grade responsive web product; no accounts or cross-device sync in MVP.
- Initial device test matrix: iOS Safari, Android Chrome, desktop Chrome.
- See DECISION_LOG.md for rationale/status.

## Multi-agent roles
- ChatGPT/Codex: orchestration, product framing, curriculum integration, planning, synthesis, QA, milestone reporting.
- Claude: independent curriculum proposer completed PRE-014; later candidate implementation agent after curriculum, design, and technical gates.
- Gemini: candidate independent research/second-opinion agent.
- NotebookLM: source-grounded synthesis over curated sources.
- Verify access/capabilities per task; never assume an agent has repository access.

## Operating rules
1. This repository is the durable source of truth.
2. Agents read master context, agent rules, assigned task, and relevant references.
3. Label FACT / FINDING / INTERPRETATION / RECOMMENDATION / ASSUMPTION / UNKNOWN / CONFLICT.
4. Preserve source inputs unchanged; resolve versions explicitly.
5. One accountable editor per file at a time.
6. Every task needs ID, owner, scope, dependencies, deliverable, acceptance criteria, stop condition.
7. Handoffs update task registry and active handoff.
8. Never claim tests or changes not verified.
9. Delegated defaults are reversible, not owner-approved facts.
10. No spending, irreversible account actions, external commitments, or public release without explicit authorization.

## Current gate
PRE-014 curriculum architecture is complete as a reconciled working default, not a learner-validated course. R1 remains a proof of concept with documented assessment/audio-cue problems and must be revised against the canonical lesson spec. Physical-device audio checks and five-person novice testing remain outstanding. No production stack is selected and no public deployment is authorized.
