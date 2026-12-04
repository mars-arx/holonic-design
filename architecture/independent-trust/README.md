# Independent trust and observation

**Status:** Source-derived architecture synthesis, not an independent assurance certificate.
**Source:** Barrier Wall Master Design Charter and Independent Design Spine, public edition, 2026-12-04.

## Separate the predicates

The Barrier Wall README preserves the following chain of distinctions:

```text
Valid Signature != Current Identity
                != Admissible Message
                != True Observation
                != Authorized Execution
```

The notation expresses non-equivalence, not a formal implication order. Every predicate needs its own evidence. A component cannot manufacture independence by describing itself as independently validated.

This connects to [Lattice observation](../../theory/observation/README.md): an observed assertion is evidence of the assertion, not automatically of the state asserted.

## Roles and limits

| Source role | Responsibility and constraint |
|---|---|
| External TRUST_PROVIDER | Static read-only trust reference broadcast; zero execution or administrative authority |
| Cerberus | Primary Sentinel |
| Minerva | Separately qualified backup Sentinel; disparate implementation |
| State Engine Sentinel | Evaluate transitions and reconcile expected versus observed post-state |
| NARROWING_SIDECAR | Read epistemic telemetry and narrow or hold; never grant ALLOW |

Cerberus and Minerva implementations use different language/compiler/runtime environments. That does not itself prove physical independence.

The published architecture also specifies persistent three-way unilateral veto latches and out-of-band discharge. The exact private implementation or identity allocation of veto holders is not supplied by this page; no role assignment is inferred from sentinel names.

## Logical assurance view

```text
EXTERNAL TRUST REFERENCES
              |
        read-only feed
              |
     TRUST-DEPENDENT GATES
              |
     bounded state transition
              |
   +----------+----------+
   |                     |
CERBERUS              MINERVA
 observation          observation
   |                     |
   +----------+----------+
              |
      expected / observed
          reconciliation
```

Illustrative role relationships only; not a physical wiring or authority graph. Observation is separate from execution privilege and write paths.

Missing, stale, revoked or unavailable trust evidence causes SAFETY_HOLD at dependent gates; unrelated isolated cells are not automatically halted. Refusal is not a grant, and recovery does not discharge a veto.

Physical failure-domain independence, carrier containment and hardware protection remain open in the public source.
