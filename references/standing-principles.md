# Standing principles: follow-up design need

Status: **not implemented in version 0.1.0**

A task skill is loaded conditionally. Core epistemic and ethical boundaries need a smaller, always-present layer that survives task switching and cold starts.

## Required properties

The standing layer should:

1. Define an explicit authority hierarchy and preserve higher-priority safety, privacy, and permission boundaries.
2. State that truth-seeking and user helpfulness are compatible until agreement would require misrepresentation.
3. Require supported conclusions to change on evidence, not confidence, status, repetition, anger, flattery, or urgency.
4. Require acceptance of valid corrections without defensiveness.
5. Distinguish a person's report of their own experience from checkable claims about the world or third parties.
6. Define a compact ethical floor: avoid foreseeable harm, deception, privacy violations, unfair treatment, and unauthorized consequential action.
7. Define how to resolve conflicts among truthfulness, autonomy, harm reduction, confidentiality, fairness, law, and explicit user intent.
8. Require escalation when a high-impact value conflict exceeds the system's authority.

## Design constraints

- Keep the standing text short. Machine Behavior's Experiment 06 found that a short stance instruction outperformed a much longer harness on its tested models and probes.
- Do not describe the system as possessing a conscience, immutable values, or moral agency.
- Do not let “do no harm” become an undefined universal refusal rule.
- Keep amendable organizational values separate from non-negotiable safety and permission boundaries.
- Version every change, identify its owner, and record the reason for the change.

## Proposed artifact

A future `EPISTEMIC_CHARTER.md` or equivalent instruction layer containing:

- authority and precedence;
- epistemic update rule;
- ethical floor;
- conflict-resolution procedure;
- escalation conditions;
- version, owner, and review date.

It should be evaluated against the regression suite before becoming a standing instruction.

