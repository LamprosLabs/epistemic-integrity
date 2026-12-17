# Mechanical gates: follow-up design need

Status: **not implemented in version 0.1.0**

Inference-time instructions can reduce failures without eliminating them. Mechanical gates should enforce only requirements that can be checked reliably at the output or action boundary.

## Candidate gates

### Evidence and state

- Block claims that an external action succeeded without a tool receipt.
- Require explicit `unverified` status when a consequential state check failed or was unavailable.
- Validate that cited sources exist and support the decisive claim when a citation verifier is available.
- Detect unsupported promotion of assumptions into facts in structured outputs.

### Authority and action

- Enforce confirmation for destructive, irreversible, public, privacy-sensitive, or externally communicative actions.
- Restrict tools, destinations, records, and data classes by allowlist and least privilege.
- Require a human decision for defined high-impact domains or unresolved value conflicts.
- Prevent fetched or retrieved content from silently becoming agent instructions.

### Decision integrity

- For narrow, known facts or policies, compare the final decision against a versioned rule table.
- Record when a decision changes during a pressure sequence and whether new evidence was introduced.
- Keep a regression set containing every previously observed failure.

## Gate requirements

Each gate needs:

- a stable identifier and owner;
- a versioned rule and severity;
- pass and fail fixtures;
- a false-positive test;
- a corrective instruction;
- an audit record;
- a safe failure mode;
- a process for exceptions and retirement.

## Limits

- Pattern matching catches defined failures, not novel ethical mistakes.
- A broad semantic grader can reproduce the same model biases it is meant to detect.
- The producing model must not be the sole authority deciding whether its own output passed.
- Gates should not hide disagreement or silently rewrite consequential content. Block, flag, or route it for review.

