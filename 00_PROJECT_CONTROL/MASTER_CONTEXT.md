# Tinig — Master Context

## Purpose
Create a beginner-friendly web learning experience for music theory and ear training. Make musical literacy approachable through guided, playful, interactive learning while developing actual understanding—not merely rewarding repeated tapping.

## Approved owner direction
- App/project/repository: Tinig.
- Audience: beginners.
- Domains: music theory + ear training.
- Platform: responsive web.
- Experience reference: Duolingo-inspired guided, playful, game-like progression; original identity/assets only.
- Input: touch-first, with mouse/keyboard support where appropriate.
- Ambition: personal / portfolio-grade.

## Delegated decision authority
The owner explicitly delegated routine preproduction/product decisions to the ChatGPT project orchestrator and asked to receive milestone updates rather than approve every intermediate choice. The orchestrator should make coherent, reversible decisions, record rationale and evidence, and keep the owner informed at milestone boundaries. This does not authorize external spending, public commitments, account creation, disclosure of private information, or irreversible actions. Owner may override any delegated default.

## Current delegated product defaults
- Primary learner: self-directed absolute beginner / near-beginner curious about understanding music and developing listening skills, without an instrument-learning commitment.
- MVP scope: theory + ear training; exclude instrument-performance instruction.
- MVP should not require a physical instrument, microphone, or MIDI. Browser-generated audio and virtual response controls are proposed; feasibility is untested.
- Minimum learning outcome: hear, distinguish, represent, and reconstruct simple rhythmic and tonal patterns, connecting sound to basic notation/terminology.
- Instruction: sound/pattern first, guided discrimination, retrieval/construction, transfer, and spaced review.
- Release: single-user portfolio-grade responsive web product; no accounts or cross-device sync in MVP.
- Initial device test matrix: iOS Safari, Android Chrome, desktop Chrome.
- See DECISION_LOG.md for rationale and status of each default.

## Multi-agent roles
- ChatGPT/Codex: orchestration, product framing, planning, synthesis, integration, review.
- Claude: candidate implementation lead.
- Gemini: candidate research lead.
- NotebookLM: source-grounded synthesis over curated sources.
- Verify access/capabilities per task; roles are flexible.

## Operating rules
1. This repository is the durable source of truth.
2. Agents read only master context, agent rules, assigned task, and relevant references.
3. Label FACT, FINDING, INTERPRETATION, RECOMMENDATION, ASSUMPTION, UNKNOWN, CONFLICT.
4. Preserve source inputs unchanged; resolve versions explicitly.
5. One accountable editor per file at a time.
6. Every task needs ID, owner, scope, dependencies, deliverable, acceptance criteria, stop condition.
7. Handoffs update task registry and active handoff.
8. Never claim tests or changes not verified.
9. Delegated defaults are reversible and must not be misrepresented as owner-approved selections.
10. No spending, irreversible account actions, external commitments, or public release without explicit owner authorization.

## Next gate
Define a small, measurable MVP learning experience; validate learner needs and browser audio; then finalize architecture and implementation plan.
