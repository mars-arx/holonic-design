# References, context substitution and safeguards

**Status:** Research draft. Source: Lattice redux, sections 8, 10, 12 and 13.

## Registry and payload separation

```text
REFERENCE OCCURRENCE
        |
    context + item       [candidate syntax]
        |
     cry-ref             [match / lock metadata]
        |
   cry-ref-data          [separate payload]
```

Double references are a direct user requirement for context substitution. The two-field context/item representation is provisional: the source leaves unresolved whether two dimensions, two successive resolution hops or both are required.

The sample has core and safety selectors and an UNBOUND active selector. Match entries have UNCONFIGURED lock state. Matching is not cryptographic binding, read permission, authentication, or authority to switch contexts.

On ambiguity, do not dereference or elevate. Missing, stale, conflicting or denied references require defined outcomes; these are not yet an implemented resolver.

## Safe handling

The user required safe copy, backup, fallback, recovery and safe defaults. The candidate safeguard fields are declarative and disabled.

| Concern | Intended boundary | Implementation status |
|---|---|---|
| Safe defaults | No implicit read, mutation, execution, disclosure or elevation | Descriptive only |
| Safe copy | Preserve source; separately stage, verify and authorize promotion | No copier configured |
| Backup | Separately check copy integrity and restorability | No backup service |
| Fallback | Verified eligible alternative, no silent authority downgrade | No fallback mechanism |
| Recovery | Evidence-based and externally authorized; stop on uncertainty | No active recovery engine |
| Integrity | Verify relevant bytes, scope and provenance | No active verifier |
| Audit and lifecycle | Record attributable decisions and explicit activation/shutdown | Template fields only |

The exact safeguarding block location and ownership remain open. No claim of operational protection follows from the presence of these fields.

## Research order from the source

Resolve reference semantics before changing payloads; distinguish the three self constituents and immutability; define sentinel algebra; specify safeguarded copy and recovery contracts; then validate concrete and adversarial fixtures.

This is a research order, not permission to execute recovery, change external state or adopt any proposed protocol.
