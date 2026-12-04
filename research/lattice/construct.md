# Universal block-encoded construct

**Status:** User-directed hierarchy with explicitly provisional realization. Source: Lattice redux, sections 7–9 and 12.

## User-directed structure

```text
construct
  block-0
    self
      ego
      core
      identification
    structure
      use

  ...

  block-(N-2)
    arbitrary data

  block-(N-1)
    cry-ref

  block-N
    cry-ref-data
```

Self and structure are siblings. The trailing block positions are relative; N is not fixed by the user. Reference metadata and data payload must occupy separate blocks.

The current empty specimen uses N = 4 with an assistant-proposed safeguards block at block-1. Its placement and field names are not adopted canon.

## Structural qualification

| Property | Historical specimen report |
|---|---|
| Illustrated blocks | 5 |
| Two-part reference occurrences | 73 |
| Corresponding registry/data slots | Present for all 73 |
| Nonempty subject payloads | 0 |
| Configured or verified locks | 0 |
| Active context | UNBOUND |
| Operational safeguards | 0 enabled |

These are historical representation-level checks. No fresh validation was run for this documentation tranche.

## Empty does not mean false

An unpopulated slot does not imply absence, falsity, inapplicability or concealment. The user explicitly prohibited JSON null; typed sentinels are required. The specimen includes UNRECORDED and UNBOUND, but the exact sentinel vocabulary and algebra remain provisional.

## Unresolved design

Block addressing, allocation and persistence; sentinel meanings; scope of immutable records; precise identity semantics; authorization of context changes; and external policy ownership.

This file describes the hierarchy without promoting the complete specimen into an accepted schema. No new JSON specimen is generated here.
