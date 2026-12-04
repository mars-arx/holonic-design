# Reconfiguration — continuity without assumed trust

**Status:** Architectural synthesis, not a demonstrated complete physical system.
**Source:** [m.A.R.S. framework](https://github.com/mars-arx/mars-arx/blob/main/README.md), Lattice research and SHSS Investigation 004.

The m.A.R.S. framework proposes locating critical configuration, observation and recovery controls outside the governed machine. Its design includes machine-mechanical configuration, an isolated hardware hypervisor, physically disconnected replacement components and a Forensic Core.

These are proposed architecture components. No complete physical realization is certified by the framework README.

## Distinct continuity questions

| Question | Concern |
|---|---|
| What is being preserved? | Evidence, information, function or obligation |
| What is replaced? | An execution instance, component or configuration |
| What identifies continuity? | Lineage, accepted state and recorded transformations |
| Who accepts the replacement? | Authorized receiving operator and independent validation |
| What authority survives? | Only what is explicitly established under the governing contract |

SHSS investigates reconstitution of logical membership without requiring the same physical execution residency. Lattice separates core lineage and contextual role. Their relation to m.A.R.S. reconfiguration is an architectural synthesis, not a verified software integration.

The Core Seed is described in the framework README as a portable template for identity, intent, state and orchestration context; unresolved information remains explicitly marked. The receiving operator establishes goals, authorization and resource bindings. A portable representation is not an activation credential.

See [continuity](../../theory/continuity/README.md), [SHSS](../../research/shss/README.md), and [recovery](../recovery/README.md).
