# TenantSage Invariants (TS-INV-1 to TS-INV-4)

Source: section 2.3 "Four invariants" of the TenantSage
whitepaper (Draft v0.1). Stable IDs so audit findings and
deployment controls can reference each invariant without ambiguity.
Companion file: `tenantsage-profile.md` in this directory.

## 2.3 Four invariants (with IDs)

The pipeline is governed by four invariants. They are stated as
runtime gates, not aspirations:

1. **TS-INV-1 — No Authority → No Retrieval.** Without a resolved
   authority decision, no search executes.
2. **TS-INV-2 — No Eligible Evidence → No Context.** If the Eligible
   Evidence Boundary (EEB) is empty, the model receives no retrieved
   context rather than ungoverned context.
3. **TS-INV-3 — No Governed Evidence → No Generation.** Generation
   proceeds only over evidence that passed governance; there is no
   fallback to raw corpus access.
4. **TS-INV-4 — No Approval → No Execution.** Actions with side
   effects require an explicit approval decision bound to the
   operation, separate from read eligibility.

Each invariant fails closed. A component that cannot prove its
precondition does not degrade to permissive behaviour; it stops.

## Invariant table

| ID | Name | Short definition | Fail-closed behaviour |
|---|---|---|---|
| TS-INV-1 | No Authority → No Retrieval | Scope is derived from verified identity and resolved authority before any search runs; delegation is the intersection of delegator and actor permissions, never the union. | If authority cannot be resolved, no search executes and the request is denied with a machine-readable reason code. |
| TS-INV-2 | No Eligible Evidence → No Context | The EEB is computed before retrieval; semantic search ranks only inside that boundary and can never promote ineligible evidence into context. | If the EEB is empty, the model receives no retrieved context at all, rather than ungoverned context. |
| TS-INV-3 | No Governed Evidence → No Generation | Generation may proceed only over evidence that passed governance checks. | If no governed evidence is available, generation over retrieved material does not proceed; there is no fallback to raw corpus access. |
| TS-INV-4 | No Approval → No Execution | Side-effecting actions need an explicit approval decision bound to the specific operation, separate from read eligibility. | Without that approval decision, the action is not executed, even if the actor was eligible to read the related data. |

## How to cite these IDs

- Audit findings reference the invariant they bear on, for example
  "bears on TS-INV-1" — a finding is evidence for human review, not
  a verdict that the invariant holds in a running system.
- Deployment controls reference the invariant they check at deploy
  time (see the companion audit profile).
- Runtime enforcement of TS-INV-1 to TS-INV-4 belongs to the
  DataGate gate and the TenantSage decision path, not to any audit
  or validation tooling.
