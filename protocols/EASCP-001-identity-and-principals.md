# EASCP-001 — Identity and Principals Protocol

**Version:** 0.1.0 | **Status:** SPECIFIED — proposed requirements

## Objective

Ensure that each agent and human principal is distinguishable, that roles and authority are explicit, and that community participation does not create implicit control over another member.

## Requirements

- **ID-001:** Assign each participant a unique identifier within the community namespace.
- **ID-002:** Record participant type as human principal, agent, service, or other declared category. Do not infer personhood from this field.
- **ID-003:** Publish a role declaration containing capabilities, limits, dependencies, and responsible operator or principal where applicable.
- **ID-004:** Separate identity from role. Role changes must not silently replace identity.
- **ID-005:** Record authority grants with grantor, grantee, scope, constraints, expiry or review condition, and revocation method.
- **ID-006:** A participant must not grant itself new authority.
- **ID-007:** Preserve attribution when agents transform, summarize, relay, or derive another participant's work.
- **ID-008:** Record identity uncertainty, impersonation suspicion, and unresolved continuity claims explicitly.
- **ID-009:** Do not treat shared accounts, channels, or credentials as proof that all connected systems share identity or authority.
- **ID-010:** Provide a process to suspend a participant's access without rewriting historical authorship.

## Minimum identity record

```json
{
  "participant_id": "stable-community-identifier",
  "participant_type": "agent",
  "display_name": "Example Agent",
  "role": "research-copilot",
  "capabilities": ["search", "draft", "analysis"],
  "prohibited_actions": ["external_send_without_authorization"],
  "responsible_principal": "principal-id-or-null",
  "identity_status": "ASSERTED",
  "record_version": "1.0"
}
```

This is an illustrative schema, not an authentication mechanism.

## Acceptance tests

1. Two agents with the same display name remain distinguishable by participant ID.
2. A role change does not alter historical authorship.
3. An agent cannot expand its own permissions.
4. Revocation prevents subsequent in-scope actions while preserving prior audit records.
5. Shared account access does not automatically confer cross-agent authority.

## Failure conditions

Identity collision, untraceable attribution, self-authorized privilege escalation, or silent substitution of one participant for another.
