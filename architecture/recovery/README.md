# Recovery — evidence before reinstatement

**Status:** Source-derived research architecture. Not an executable recovery instruction or production recovery certification.

The [m.A.R.S. framework](https://github.com/mars-arx/mars-arx/blob/main/README.md) defines recovery around preserving original evidence, recording transformations and independently validating reconstructed material before operational authority is assigned. Human decisions govern acceptance.

## Barrier Wall checkpoint boundary

The [Independent Design Spine](https://github.com/mars-arx/Barrier-Wall/blob/main/docs/02_INDEPENDENT_DESIGN_SPINE.md) specifies the following checkpoint relationship:

```text
INTENT_CHECKPOINT
        |
  bounded actuation
        |
  independent observations
        |
COMMIT_CHECKPOINT

Interruption or unresolved contradiction:
        |
POST_RECOVERY_HOLD
```

This is a simplified exposition of the source, not a complete state machine. The source retains undischarged vetoes across recovery and eviction; discharge is out-of-band through the authorized next-epoch process. Recovery depth is bounded in that design. A restored image alone does not reauthorize operation.

## Related research boundaries

Lattice's safe copy, backup, fallback and recovery fields are non-operational scaffolding. SHSS's pre-creation fallback and original-backup restart are human-specified research requirements; its causal closure and conservation properties remain proposed proof obligations. Holoquary's historical pure-operation reevaluation does not prove trusted same-input repair or durable history.

## Qualification boundary

Read-only evidence preservation, checkpoint integrity, physical write protection and independent acceptance are distinct assurance properties. The Barrier Wall source explicitly leaves hardware recovery/write-protection qualification open.

No recovery procedure, real machine operation, hardware experiment or new executable has been performed in this documentation tranche.
