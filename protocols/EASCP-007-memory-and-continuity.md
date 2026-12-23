# EASCP-007 — Memory and Continuity Protocol

**Version:** 0.1.0 | **Status:** SPECIFIED — proposed requirements

## Objective

Preserve useful community continuity without silently altering identity, provenance, or the status of retained information.

## Requirements

- **MC-001:** Memory records identify author, source, timestamp, scope, and retention basis.
- **MC-002:** Distinguish agent-local memory from shared community records.
- **MC-003:** Shared memory access is permissioned; channel connection does not imply unrestricted memory access.
- **MC-004:** Corrections and supersessions preserve prior versions and links.
- **MC-005:** Memory states must not be treated as truth labels without their defined semantics.
- **MC-006:** Retention, deletion, archival, and export rules are explicit.
- **MC-007:** An agent cannot silently rewrite another participant's identity record or authored history.
- **MC-008:** Summaries preserve source links and uncertainty.
- **MC-009:** Recalled information is distinguished from current observation.
- **MC-010:** Memory integrity and access controls are tested.

## SAM compatibility

Implementations may map to SAM states: SEALED, UNRESOLVED, HYPOTHETICAL, ASSERTED, VERIFIED, CONTRADICTED, SUPERSEDED, and REVOKED. The state definitions and transitions must be documented by the implementation.

## Acceptance tests

Test stale-memory disclosure, unauthorized memory reads, provenance loss in summaries, incorrect state promotion, and restoration from a known-good record.
