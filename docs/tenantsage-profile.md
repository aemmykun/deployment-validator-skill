# TenantSage Audit Profile for governed-code-audit-skill

Status: published 21 December 2026.

Purpose: when a reviewer runs the governed-code-audit-skill
`agent_governance` scope against TenantSage or DataGate code, this
profile maps each finding category to the TenantSage invariants
(TS-INV-1 to TS-INV-4, defined in the companion file
`tenantsage-invariants.md` in this directory) so findings read as evidence
against the model, not only as generic agent-governance remarks.

## Mapping: agent_governance finding categories → invariants

| Finding category | Primary invariant | Also bears on | What the reviewer is checking |
|---|---|---|---|
| Authority | TS-INV-1 | TS-INV-4 | Scope is derived from verified identity, not asserted by the caller; delegation is intersection, not union; unresolved authority stops retrieval. |
| Tool permissions | TS-INV-4 | TS-INV-1 | Each tool call is bound to a specific resource and operation with an explicit approval decision; read eligibility never implies execution rights. |
| Prompt-injection surface | TS-INV-2 | TS-INV-3 | Untrusted content cannot widen the Eligible Evidence Boundary or promote ineligible evidence into context; generation runs only over governed evidence. |
| Cross-tenant isolation | TS-INV-1 | TS-INV-2 | The customer/family boundary is structural; data attached at FAMILY, PARENT or CHILD level stays inside its family; a child scope derives governance from its parent. |
| Provenance | TS-INV-3 | TS-INV-2 | Every piece of evidence used in generation can be traced to a governed source and a decision; nothing is fabricated — no invented hashes, signatures or tool runs. |
| Audit logging | TS-INV-1 | TS-INV-4 | Every authority and approval decision leaves a record in a tamper-evident, hash-chained audit log, with machine-readable reason codes for denials. |

A finding may cite more than one invariant. The primary invariant is
the one whose runtime gate would stop the failure the finding
describes.

## Deployment-validator controls TS-001 to TS-005 (proposal)

No TS-001 to TS-005 controls exist in the current documents; the IDs
below are a **proposal** for the deployment-validator-skill, drafted
here so the three artifacts can line up. They are not implemented
and must not be cited as existing controls.

| Proposed ID | Check (deploy time) | Invariant |
|---|---|---|
| TS-001 | Default-deny posture is configured; unknown or unresolved authority is denied, not allowed. | TS-INV-1 |
| TS-002 | Retrieval path resolves the EEB before any search executes; empty EEB yields no context. | TS-INV-2 |
| TS-003 | Generation path has no fallback to raw corpus access when governed evidence is absent. | TS-INV-3 |
| TS-004 | Side-effecting operations require an approval decision bound to the operation, checked separately from read eligibility. | TS-INV-4 |
| TS-005 | Audit logging is enabled and writing to the tamper-evident, hash-chained log before traffic is accepted; failure to write the audit record fails closed. | TS-INV-1, TS-INV-4 |

## Assurance narrative — what each artifact does and does not do

- **The paper** defines the model and the claim boundary. It is a
  statement of design and measured results, not proof that any given
  deployment is secure.
- **governed-code-audit-skill** is advisory only. It is read-only,
  fail-closed on missing context, and produces structured findings
  for human review. It makes no release-gate decision and enforces
  nothing. A clean audit report is evidence about code, not a
  guarantee about a running system.
- **deployment-validator-skill** checks deployment posture against
  controls and can fail a deployment that does not conform. It
  checks configuration at deploy time; it does not make runtime
  authority decisions.
- **DataGate** is where enforcement lives. The gate resolves
  authority before protected access, issues bound short-lived
  tickets, verifies every protected request, and records every
  decision. Claims of the form "governance is enforced" may only be
  backed by the gate's runtime behaviour, never by the audit skill
  or the validator alone.
- **Host dependence, stated plainly:** loading a SKILL.md does not
  install anything. Whether a skill is registered, what tools it may
  call, and what permissions it runs with depend entirely on the
  host framework the reviewer uses. Results obtained under one host
  do not automatically transfer to another, and any published
  findings should name the host and its permission configuration.

## Traceability chain

Paper invariant (TS-INV-1 to TS-INV-4) → audit finding category
(this profile) → proposed deployment control (TS-001 to TS-005) →
runtime gate behaviour (DataGate). A reviewer can follow that chain
in either direction without guessing which claim a finding bears on.
