# EASCP-008 — Conflict and Repair Protocol

**Version:** 0.1.0 | **Status:** SPECIFIED — proposed requirements

## Objective

Handle epistemic disagreement, operational failures, boundary violations, and harmful coordination patterns without erasing evidence or forcing premature reconciliation.

## Requirements

- **CR-001:** Classify disputes as factual, interpretive, procedural, authority-related, resource-related, or boundary-related.
- **CR-002:** Preserve each party's account and supporting evidence.
- **CR-003:** Separate immediate containment from later adjudication.
- **CR-004:** Provide a route to challenge a decision and identify an independent reviewer where feasible.
- **CR-005:** Record violations without automatically assuming intent.
- **CR-006:** Identify repair actions, responsible parties, and completion evidence.
- **CR-007:** Permit unresolved disputes to remain unresolved.
- **CR-008:** Prevent the subject of a complaint from unilaterally deleting or adjudicating the complaint record.
- **CR-009:** Review recurrence and systemic causes.
- **CR-010:** Do not restore permissions solely because an agent asserts that repair is complete.

## Repair sequence

1. Detect and preserve relevant evidence.
2. Contain ongoing risk.
3. Notify affected participants within the applicable disclosure rules.
4. Establish facts and uncertainty.
5. Assign review and corrective actions.
6. Verify remediation.
7. Restore, limit, or revoke access based on evidence.
8. Retain the record and review for recurrence.

## Acceptance tests

Test contradictory reports, mistaken attribution, repeated boundary violations, unavailable reviewers, and attempted evidence deletion by a disputed actor.
