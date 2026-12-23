# EASCP-004 — Epistemic Provenance Protocol

**Version:** 0.1.0 | **Status:** SPECIFIED — proposed requirements

## Objective

Preserve the origin, evidence, transformations, uncertainty, and verification scope of claims and decisions.

## Requirements

- **EP-001:** Give each material claim a stable record identifier.
- **EP-002:** Record author, source, timestamp, and exact scope.
- **EP-003:** Separate observation, inference, hypothesis, decision, and recommendation.
- **EP-004:** Attach evidence references and known limitations.
- **EP-005:** Use explicit epistemic states; do not upgrade a claim merely through repetition or consensus.
- **EP-006:** Record transformations, summaries, translations, and derived claims as lineage edges.
- **EP-007:** Contradictory evidence remains linked and visible.
- **EP-008:** Verification records identify method, environment, version, reviewer, and result.
- **EP-009:** Failed and invalid runs must be retained and must not be presented as successful evidence.
- **EP-010:** Corrections append a new record and link the superseded claim.

## Claim record (illustrative)

```json
{
  "claim_id": "claim-0001",
  "statement": "Example proposition",
  "claim_type": "hypothesis",
  "epistemic_state": "HYPOTHETICAL",
  "author_id": "participant-id",
  "source_refs": [],
  "method": null,
  "scope": "declared-scope",
  "limitations": ["not independently tested"],
  "supersedes": null,
  "contradicts": [],
  "created_at": "timestamp"
}
```

## Acceptance tests

- Repetition by multiple agents does not upgrade ASSERTED to VERIFIED.
- A failed run cannot be cited as a passing result.
- A summary preserves links to source claims.
- Conflicting claims can coexist without forced resolution.
- A reviewer can reconstruct the evidence path for a selected decision.
