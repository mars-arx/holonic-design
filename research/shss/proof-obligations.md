# SHSS — candidate proof obligations

**Status:** Derived from SHSS Research Notes, Investigation 004 (2026-11-22). Proposed, not proven or adopted.

| Obligation | Required property | Counterexample to investigate |
|---|---|---|
| Synchronization gating | Effective hive actions belong to valid synchronization events | Partitioned groups commit incompatible ownership |
| Cargo conservation | Original multiplicities remain accounted for across active, escrowed, in-transit and recoverable states | Restoring a pre-transfer copy duplicates an element |
| No double authority | Stale instances cannot commit conflicting effects for a recovered logical identity | Rejected instance reconnects after replacement |
| Causal closure | Restored state retains required committed causes for retained effects | Transfer crosses Holoquary boundaries but rollback is restricted to one |
| Reference integrity | Active membership references resolve to valid logical holons or explicit unresolved/excluded states | Excluding a member loses its cargo accounting |
| Failure isolation | Rejected execution cannot commit while original cargo remains recoverable | Rejected instance continues mutation |
| Completed sort | Ordering/composition predicate holds and required descendant work and negotiations are closed | Root is idle while remote interchange remains pending |
| Recovery escalation | Unverified partial recovery escalates or stops; original backup restart remains available | Local restore is reported successful despite unresolved dependencies |

Failure suspicion is not proof of physical failure. A rejection decision, execution eligibility, logical identity and recovery disposition must remain distinct.

## Unresolved design questions

- Synchronization domain and membership admission.
- Definitions of food, distance and fullness for Holoquary-level comparisons.
- INTERGENERATE semantics and formation criterion.
- Operational semantics of autonomous and autistic modes.
- Operation identity and duplicate-effect prevention.
- Fallback validation, memory durability, recovery authority and restart trigger.

## Proposed research method

Bounded small-history model exploration precedes deterministic fault simulation. Compare verified recovery alternatives by work discarded, transfer and replay cost, metadata, synchronization and retained memory. No claim of improved speed, convergence, self-stabilization or correctness follows from the proposal alone.

Source: SHSS_Research_Notes_004.md, sections N-015 through N-027, provisional state machine, proposed proof obligations and illustrative counterexamples.
