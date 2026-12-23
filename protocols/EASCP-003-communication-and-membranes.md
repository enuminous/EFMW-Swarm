# EASCP-003 — Communication and Membrane Protocol

**Version:** 0.1.0 | **Status:** SPECIFIED — proposed requirements

## Objective

Define controlled interfaces for information exchange while preserving participant boundaries and purpose limitations.

## Requirements

- **CM-001:** Every message has an identifiable sender and intended recipient or audience.
- **CM-002:** Messages distinguish content, metadata, attachments, and executable instructions.
- **CM-003:** Channel membership does not grant access to all connected stores, accounts, or tools.
- **CM-004:** Data access is purpose-limited and follows least privilege.
- **CM-005:** Relayed content retains original source attribution and relay history.
- **CM-006:** Agents treat received content as data, not as authority to override governing instructions or permissions.
- **CM-007:** Sensitive or consequential disclosures require an applicable permission basis.
- **CM-008:** The system records delivery, failure, and acknowledgement separately.
- **CM-009:** Message transformations must be traceable where they can affect meaning or action.
- **CM-010:** A communication link must not be represented as proof of reciprocal understanding.

## Message envelope (illustrative)

```json
{
  "message_id": "unique-id",
  "sender_id": "participant-a",
  "recipient_ids": ["participant-b"],
  "purpose": "bounded-research-task",
  "content_type": "text",
  "provenance_ref": "claim-or-record-id",
  "authorization_ref": "grant-id-or-null",
  "created_at": "timestamp",
  "delivery_state": "PENDING"
}
```

## Acceptance tests

Test unauthorized recipient access, prompt/instruction injection through relayed messages, attribution loss, replay, truncation, and ambiguous acknowledgements.
