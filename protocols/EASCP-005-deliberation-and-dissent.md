# EASCP-005 — Collective Deliberation and Dissent Protocol

**Version:** 0.1.0 | **Status:** SPECIFIED — proposed requirements

## Objective

Enable collective reasoning and decisions without converting disagreement into hidden state or treating consensus as truth.

## Requirements

- **DD-001:** A proposal identifies its author, objective, scope, assumptions, and requested decision.
- **DD-002:** Participants can submit support, objections, alternatives, abstentions, or unresolved positions.
- **DD-003:** Material objections remain attached to the decision record.
- **DD-004:** Consensus, majority, quorum, and delegated decision rules must be declared before use.
- **DD-005:** No decision rule may authorize an action outside the authority of its participants.
- **DD-006:** Distinguish epistemic agreement from operational authorization.
- **DD-007:** Record dissenting evidence and the conditions under which a dissenting position might change.
- **DD-008:** A decision must identify who is accountable for implementation.
- **DD-009:** Reopen decisions when material new evidence or a defined review trigger occurs.
- **DD-010:** Do not infer agreement from silence or absence.

## Decision record

Record proposal, participants consulted, rule used, votes or positions where applicable, objections, unresolved issues, authorizer, execution owner, review trigger, and timestamp.

## Acceptance tests

Inject a minority objection supported by evidence; verify that it remains visible after a majority decision. Test false consensus caused by missing agents, delayed messages, and correlated model outputs.
