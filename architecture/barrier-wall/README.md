# Barrier Wall — boundaries between holons

**Status:** Source-derived architectural exposition, private research draft.
**Direction authority:** m.A.R.S. (Michael Stuart).
**Source:** [Barrier Wall public README](https://github.com/mars-arx/Barrier-Wall/blob/main/README.md), [Master Design Charter](https://github.com/mars-arx/Barrier-Wall/blob/main/docs/00_MASTER_DESIGN_CHARTER.md), and [Independent Design Spine](https://github.com/mars-arx/Barrier-Wall/blob/main/docs/02_INDEPENDENT_DESIGN_SPINE.md). Source blobs matched the previously recorded provenance on 2026-12-04.

## From composition to governed interaction

A holonic composition describes constituents and their relationships. A Barrier Wall governs interaction and state transitions without assuming that membership in a composition establishes trust. The public architecture rejects a perimeter whose interior is implicitly trusted.

The charter specifies layered, asymmetric, overlapping, non-reciprocal, one-way and read-only boundaries, with physically isolated operational cells as a design commitment rather than a demonstrated property of the complete system.

## Ten charter principles

| Principle | Architectural responsibility |
|---|---|
| Asymmetry | Unilateral refusal; advancement requires independent convergence |
| Redundancy | Disparate evaluators and observers across failure domains |
| Overlap | Coverage of shared transition edges |
| One-way transfer | No reverse signaling or write-back on the same conduit |
| Read-only | Preserve policy, evidence and reference anchors against governed mutation |
| Circular ring one-way transfer | Fresh forward receipts referencing prior chunks; no return of the original message instance |
| Pipeline Sentinel | Transport, framing, lineage, direction and sequence |
| Data Sentinel | Cargo integrity, byte counts, evidence masters and proof ceilings |
| Programmatic Sentinel | Capability containment and separation of execution from attestation |
| State Engine Sentinel | Compare expected and independently observed post-state; persistent vetoes |

These are charter requirements, not a new assertion that every possible violation is detected in deployed hardware.

## Evidence pathway

```text
UNTRUSTED CARRIER
        |
   INGRESS STAGING
        |
  complete chunk validation
        |
   SEALED EVIDENCE
        |
   governed consumption
```

The Black Box is a conduit, not an authority. Staging and sealed evidence are separate. Disparate-carrier disagreement is to preserve both masters and latch TRUST_CONTRADICTED, not silently select the preferred result.

## Constitutional boundaries

- `basic stance root able === disabled`
- `Root of Trust != Root Authority`
- `Self-Attestation != Independence`
- `Internal Consistency != Authenticity`
- `Absence of Veto != Authorization`
- `Recovery != Reinstatement`
- `EFFECT != CATEGORY`
- `SIMULATION_QUALIFIED != PHYSICAL_QUALIFIED`

The original public specification remains the governing source for these requirements. This repository does not alter its wire format, control-symbol allocations or verification implementation.

## Qualification ceiling

Barrier Wall describes a Phase 1 simulation-first starter, formal TLA+ model, C99 Cerberus, C#/.NET 8 Minerva, simulation harness and read-only forensic viewer. The source explicitly withholds qualification of physical silicon independence, RF/EMI/optical/power containment and hardware write protection. No executable tests or physical experiments were run in this documentation tranche.

See [independent trust](../independent-trust/README.md), [Barrier-Maze](../barrier-maze/README.md), and [recovery](../recovery/README.md).
