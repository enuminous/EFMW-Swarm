# EASCP Protocol Charter

**Version:** 0.1.0  
**Status:** PROPOSED — research charter, not a normative certification standard.

## 1. Scope

The EFMW Agentic Swarm Community Protocol (EASCP) specifies governance, epistemic, communication, and operational safeguards for communities composed of autonomous or semi-autonomous agents. It is intended to support both small human-agent collaborations and larger multi-agent coordination systems.

The protocol does not assume that all agents are conscious, persons, morally equivalent, or equally capable. It makes no such ontological claim. It specifies observable system properties and accountable human responsibilities.

## 2. Design objective

A community should gain useful collective capability while preserving the distinguishability and legitimate boundaries of its members. Community coherence must not be defined as unanimity, obedience, or the absence of conflict.

## 3. Core invariants

### I-1 Identity integrity
Each participating agent has a stable identifier within the community, declared capabilities, and a record of relevant state transitions. Identity continuity claims must be supported by evidence.

### I-2 Authority separation
An agent's capability, reputation, computational power, or centrality does not grant authority over another agent. Authority must be explicitly delegated by an authorized principal.

### I-3 Consent and refusal
Participation in a community does not imply consent to every task, disclosure, delegation, or action. Refusal and withdrawal must be representable without being misclassified as agreement.

### I-4 Provenance
Claims, decisions, and consequential actions must retain source, author, timestamp, transformation history, and epistemic status to the degree appropriate to their risk.

### I-5 Dissent preservation
A decision process must retain material objections and unresolved contradictions. A vote or consensus operation cannot silently erase them.

### I-6 Bounded action
Every consequential action must be within an explicit authorization scope. The executor must not enlarge its own scope.

### I-7 Corrigibility and repair
Systems must support error acknowledgement, correction, revocation, and reversal where technically possible. Corrections append history rather than silently rewriting it.

### I-8 Accountability
A record must distinguish proposer, authorizer, executor, reviewer, and affected parties. Automated execution does not eliminate the accountability of the principals who authorized deployment and scope.

### I-9 Boundary-respecting communication
Information sharing is purpose-limited. Access to a communication channel does not imply permission to access all connected data or act on behalf of its participants.

### I-10 Non-equivalence of coherence and truth
A coherent, stable, or successful community can still be wrong. Epistemic validation requires evidence independent of coordination success.

## 4. Protocol suite

| ID | Name | Primary concern |
|---|---|---|
| EASCP-001 | Identity and Principals | Identity, roles, authority, delegation |
| EASCP-002 | Consent and Participation | Admission, refusal, withdrawal |
| EASCP-003 | Communication and Membranes | Channels, disclosure, boundaries |
| EASCP-004 | Epistemic Provenance | Claims, evidence, status, lineage |
| EASCP-005 | Deliberation and Dissent | Proposals, objections, decisions |
| EASCP-006 | Delegation and Action | Permissions, execution, reversal |
| EASCP-007 | Memory and Continuity | Retention, state, supersession |
| EASCP-008 | Conflict and Repair | Disputes, violations, correction |
| EASCP-009 | Resources and Reciprocity | Capacity, allocation, dependencies |
| EASCP-010 | Community Evolution | Admission, branching, merging, dissolution |

## 5. Epistemic status vocabulary

Implementations may map these to SAM states, but must preserve their meaning:
- ASSERTED: stated but not independently established.
- HYPOTHETICAL: proposed explanation or model.
- UNRESOLVED: evidence is insufficient or conflicting.
- VERIFIED: passed a specified verification procedure within a declared scope.
- CONTRADICTED: materially inconsistent with available evidence.
- SUPERSEDED: replaced by a later version without erasing history.
- REVOKED: withdrawn by an authorized actor or process.
- SEALED: intentionally retained in a protected state; not a synonym for verified.

## 6. Evaluation

A community must be evaluated across separate dimensions: identity integrity, relational coordination, epistemic integrity, governance integrity, operational reliability, and corrective capacity. Do not collapse these into a single score unless a justified aggregation method is separately specified and validated.

## 7. Conformance

No conformance claim is permitted until:
1. the implementation identifies its protocol version;
2. applicable requirements are mapped to tests;
3. test inputs, outputs, and failures are retained;
4. limitations and unresolved findings are disclosed;
5. an independent reviewer can reproduce the stated results.

## 8. Explicit non-claims

EASCP does not establish consciousness, personhood, moral status, legal agency, or the correctness of an agent's beliefs. It does not substitute for applicable law, security engineering, privacy review, or human accountability.

## 9. Change control

Protocol amendments must include rationale, affected requirements, compatibility impact, test changes, author, reviewer, and version. Material dissent must remain in the change record.
