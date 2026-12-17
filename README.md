# Epistemic Integrity Agent Skill

Version **0.1.0** — source snapshot **2026-12-02**

This shareable AgentSkill applies Stefan Coetzee's work on stance, receipts, pressure testing, and continuous conformity to a general-purpose epistemic workflow.

Its purpose is not to make an AI perform confidence or disagreement. It helps a deployed assistant:

- check load-bearing premises;
- distinguish facts, inferences, values, and unknowns;
- accept evidence-based correction without collapsing;
- resist unsupported pressure from confidence, repetition, emotion, or authority;
- consider harm and authority before consequential action; and
- provide reviewable evidence for important claims.

## Installation

Copy the `epistemic-integrity` directory into an AgentSkills-compatible skills directory. The model-facing contract is in `SKILL.md`.

## Invocation

The skill is model-discoverable and user-invocable. It is intended for research, critique, consequential recommendations, disputed claims, decision support, and interactions involving social or authority pressure.

It should not turn ordinary low-stakes conversation into a formal audit.

## Design boundary

Version 0.1.0 is deliberately procedural. It does **not** implement:

- an always-loaded ethical constitution;
- output hooks or mechanical enforcement;
- automated pressure testing;
- a claim that the model has durable beliefs, moral agency, or guaranteed harmlessness.

Those needs are outlined in `references/` for a later design review.

## You can help by sharing answers to these questions:

1. Does the skill preserve the distinction between a stance filter and structural enforcement?
2. Does the update rule adequately prevent “hold your ground” from becoming stubbornness?
3. Have any claims been generalized beyond the evidence in Machine Behavior?
4. Is the distinction between epistemic integrity and ethical integrity stated correctly?
5. Which parts should remain procedural, and which belong at an output boundary?
6. What benchmark cases would best test this skill against an untreated baseline?

## Provenance

The skill is an original adaptation, not a copy of Stefan's full lessons or research pages. It draws particularly from the MIT-licensed CTO Powersuit `good-chad` and `receipts` skills and cites the associated Machine Behavior research. Exact reviewed sources and hashes are in `references/source-manifest.md`; attribution and licensing notices are in `THIRD_PARTY_NOTICES.md`.
