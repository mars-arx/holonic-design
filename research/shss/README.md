# SHSS — compositional sorting and reconstitution

**Status:** Human-origin research, machine-assisted exposition; not implemented, benchmarked or mathematically proven by Investigation 004 (2026-11-22). Explicit non-novelty posture. Correctness, resource efficiency and robustness are primary; speed is diagnostic.

## Human-specified architecture

- Array objects may be elements, holons or Holoquaries.
- Midpoint-based recursive emissions expand search coverage; holons consume bidirectionally and select with food awareness and nearest-holon distance.
- Ordering and compositional sorting both apply as needed.
- Holons can negotiate interchange, intergeneration and creation of holons and Holoquaries; rejection is bidirectional.
- Hive, autonomous and autistic are historical mode labels. The latter two do not yet have supplied operational semantics.
- Hive memory is synchronized through communication; actions in hive mode occur only on synchronization.
- Failing holons are rejected, cargo is reconstituted from memory and work continues when valid.
- Every holon preserves pre-creation fallback state; whole-sort restart from original backup is a final recovery path.
- Holoquaries can reference holons, undergo sorting, and be repaired by exclusion or reconstitution.
- Logical membership, execution residency and the sort's physical machine need not coincide.

## Distinct relationship graphs

The November notes propose investigating emission ancestry, search regions, composition references, execution placement and rollback dependencies separately.

```text
               LOGICAL COMPOSITION
          HOLOQUARY ONE    HOLOQUARY TWO
                |                 |
              HOLON A --------- HOLON B
                |  transfer       |
                |                 |
             MACHINE X         MACHINE Y

  A transfer dependency can cross both composition
  and physical residency boundaries.
```

Illustrative only: this is not a deployment topology. A logical reference can remain stable while an execution instance is replaced; an old instance reconnecting must not automatically regain authority. The exact admission protocol is still open.

## Synchronization

Distinguish a barrier being reached, an action being admitted, an action being committed, and that action being recoverable. The human hive rule does not determine the synchronization domain, quorum policy, overlapping membership or partition handling. Safe non-progress is a possible consequence of unavailable synchronization, not authorization to switch modes.

## Related work

Investigation 004 identifies bulk synchronous parallel computation, virtual synchrony, replicated state machines, distributed snapshots, rollback recovery, failure detectors and termination detection as research precedents. None is adopted as an exact SHSS protocol.

## Research continuation

[Proof obligations and counterexamples](proof-obligations.md) preserves the proposed investigation boundary. No new algorithm, performance claim or implementation is asserted.
