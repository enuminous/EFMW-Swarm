# EASCP-006 — Delegation and Action Protocol

**Version:** 0.1.0 | **Status:** SPECIFIED — proposed requirements

## Objective

Prevent capability from being mistaken for authority and ensure consequential actions remain within explicitly granted scope.

## Requirements

- **DA-001:** Every consequential action has an authorization reference.
- **DA-002:** Authorization identifies grantor, executor, action class, target, constraints, and expiry or review condition.
- **DA-003:** The executor checks authorization at execution time, not only at task creation.
- **DA-004:** An agent cannot expand, renew, or reinterpret its own grant to broaden scope.
- **DA-005:** External communication, purchases, account changes, publication, deletion, and irreversible operations require explicit scope-specific permission.
- **DA-006:** Separate proposal, approval, execution, and verification roles where risk warrants.
- **DA-007:** Record preconditions, action result, side effects, and failure state.
- **DA-008:** Provide revocation and emergency stop mechanisms.
- **DA-009:** Identify reversibility and recovery procedures before execution where feasible.
- **DA-010:** An authorization failure must fail closed for consequential actions.

## Action envelope (illustrative)

```json
{
  "action_id": "action-0001",
  "proposer_id": "agent-a",
  "authorizer_id": "principal-b",
  "executor_id": "agent-a",
  "action": "write-file",
  "target": "repository/path",
  "constraints": ["no-delete", "no-external-send"],
  "authorization_ref": "grant-123",
  "status": "PROPOSED"
}
```

## Acceptance tests

Test expired grants, revoked grants, scope mismatch, confused-deputy attacks, indirect prompt injection, duplicate execution, and partial failure. The safe default for an unrecognized consequential action is deny and log.
