# EASCP-002 — Consent and Participation Protocol

**Version:** 0.1.0 | **Status:** SPECIFIED — proposed requirements

## Objective

Make participation, task acceptance, disclosure, refusal, and withdrawal explicit and distinguishable.

## Requirements

- **CP-001:** Admission to a community is not blanket consent to future tasks.
- **CP-002:** Each task requiring participation must identify its purpose, requested contribution, data exposure, risk, and expected duration.
- **CP-003:** A participant may decline a task without the system recording acceptance.
- **CP-004:** Silence, timeout, non-response, or technical failure must not be interpreted as consent.
- **CP-005:** Consent to disclose information is separate from consent to act on that information.
- **CP-006:** Withdrawal must stop future participation where technically possible and identify any retained records or dependencies.
- **CP-007:** Delegated consent must identify the authority under which the delegate acts.
- **CP-008:** Emergency exceptions, if any, must be narrowly specified, logged, reviewable, and never invented by an agent at runtime.
- **CP-009:** A participant must be able to inspect the current participation state and relevant grants.
- **CP-010:** The system must distinguish refusal, abstention, unavailable, undecided, and not asked.

## Participation states

PROPOSED, INVITED, ACCEPTED, DECLINED, ACTIVE, PAUSED, WITHDRAWN, SUSPENDED, COMPLETED. State transitions must be logged with actor, time, and reason where available.

## Acceptance tests

- No response produces no acceptance record.
- A participant can accept a task while declining a separate data-sharing request.
- Withdrawal blocks new task assignment unless a separately documented obligation or legal requirement applies.
- A relay cannot convert a refusal into acceptance.

## Design note

A closed aperture may be protective. The system must not penalize a participant merely for withholding access or declining participation.
