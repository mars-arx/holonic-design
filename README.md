# Holonic Design

**From parts and wholes to independently observable, governed systems**

Direction authority: **m.A.R.S. (Michael Stuart)** · Private research repository · Initial documentation population complete

Research context: [m.A.R.S. — Machine Mechanical Automatic Reconfiguration and Recovery System](https://github.com/mars-arx/mars-arx)

> A system is not trustworthy merely because its components describe themselves as trustworthy. Its composition, observations, evidence, and authority must be distinguishable.

Holonic design begins with a simple relationship: a constituent can be a whole in its own right and part of a larger whole. Our research extends that relationship into computation, universal description, observation, governed interaction and continuity under loss of trust.

This repository brings those research lines together. It is a foundation for studying their relationships, not a single executable system. Established holonic theory is distinguished from human-origin project direction, machine-assisted prototypes, historical test reports and explanatory synthesis.

**Status:** Private research draft; 23 Markdown documents including this overview. Four initial documentation tranches are complete. Internal Holoquary and Lattice material remains subject to publication review. No license has been selected for this repository, no production release is authorized, and no complete physical system is certified. Revision: 2026-12-04, following initial repository population.

## Research at a glance

```text
                       HOLONIC DESIGN
                             |
       +---------------------+---------------------+
       |                     |                     |
  DESCRIPTION            COMPOSITION          OBSERVATION
  Lattice                Holoquary            Manifestation
  Decomposition          SHSS                 Evidence
       |                     |                     |
       +---------------------+---------------------+
                             |
                   GOVERNED INTERACTION
                   Barrier Wall / Barrier-Maze
                             |
                   INDEPENDENT TRUST
                   Authority containment
                             |
                   GOVERNED CONTINUITY
                   Reconfiguration / recovery
```

The diagram is a reading map, not an execution order, physical topology or verified dependency graph.

| Research question | Start here |
|---|---|
| What is a holon and how does it relate to a whole? | [Fundamentals below](#part-i--fundamentals) · [Terminology](fundamentals/terminology.md) |
| How can computational constituents compose and reuse work? | [Holoquary](research/holoquary/README.md) |
| How can compositions be synchronized, sorted and reconstituted? | [SHSS](research/shss/README.md) |
| How can different kinds of entities share a representation? | [Lattice](research/lattice/README.md) · [Decomposition](research/decomposition/README.md) |
| What can be established about an entity? | [Observation](theory/observation/README.md) · [Identity](theory/identity/README.md) · [Relationships](theory/relationships/README.md) |
| What interactions are permitted, and who establishes trust? | [Barrier Wall](architecture/barrier-wall/README.md) · [Barrier-Maze](architecture/barrier-maze/README.md) · [Independent trust](architecture/independent-trust/README.md) · [Authority](theory/authority/README.md) |
| What may survive the loss of confidence in an instance? | [Continuity](theory/continuity/README.md) · [Reconfiguration](architecture/reconfiguration/README.md) · [Recovery](architecture/recovery/README.md) |

## Contents

- [Part I — Fundamentals](#part-i--fundamentals)
- [Part II — Theory and engineering](#part-ii--theory-and-engineering)
- [Part III — Our work](#part-iii--our-work)
- [Part IV — Research and qualification](#part-iv--research-and-qualification)
- [Repository guide](#repository-guide)
- [References](#references)

---

## Part I — Fundamentals

### 1. What is a holon?

A holon is a constituent of a larger whole that can also be understood as a whole in its own right. The concept was introduced by Arthur Koestler in *The Ghost in the Machine* (1967), and elaborated in his subsequent work on self-regulating open hierarchic order.[1]

Consider a bicycle. Its wheel is a component of the bicycle, yet the wheel itself is an organized assembly of constituents. A wheel can be examined as a unit without ignoring its internal composition or its relationship to the bicycle.

```text
Bicycle
  |
  +-- Frame
  +-- Wheel assembly
  |     +-- Hub
  |     +-- Rim
  |     +-- Spokes
  +-- Drivetrain
```

The example illustrates the part-whole relationship. It does not establish that a wheel has independent decision-making capability. In engineering, the amount and kind of autonomy must be defined for the particular holon.

### 2. What is a holarchy?

A holarchy is an organization of holons. It describes nested or otherwise organized part-whole relationships. In engineered systems, these may be complemented by coordination and dependency relationships that cross levels or connect peers.

A hospital provides an intuitive example: departments belong to the hospital, teams belong to departments, and individuals belong to teams. Yet those units retain distinct responsibilities and can also participate in arrangements that cross departmental boundaries.

```text
Hospital
  +-- Department A
  |     +-- Clinical team
  +-- Department B
        +-- Diagnostic team

Clinical team <---- coordination ----> Diagnostic team
```

The containment relationship is not the same relationship as communication, dependency, or authority. A diagram of organizational composition cannot establish which actions are permitted.

### 3. Why use holonic design?

Holonic design gives us a way to reason about complexity without treating a system either as an indivisible black box or as an unstructured collection of parts. A constituent can be studied locally, then in relation to the whole that depends on it.

| Design concern | Question |
|---|---|
| Composition | What constitutes this unit? |
| Boundary | What separates it from its environment? |
| Function | What does it do, and for whom? |
| Autonomy | What decisions or operations can it perform locally? |
| Integration | How does it cooperate with other units? |
| Dependency | What does it require to function? |
| Continuity | What must remain identifiable when it changes? |
| Observation | What can another unit establish about it? |

The first six concerns are broadly applicable to system decomposition. The last two become especially important in our defensive systems research.

## Part II — Theory and engineering

### 4. The two faces of the holon

Koestler's Janus analogy describes the dual character of a holon: it maintains a degree of individual organization while participating in a larger order. His account distinguishes self-assertive and integrative tendencies, and separates relatively stable rules from flexible choices within those rules.[1]

```text
                 Larger organization
                         ^
                         | Integration
                  +-------------+
                  |    Holon    |
                  +-------------+
                         | Local organization
                         v
                   Constituents
```

For an engineered system, the useful distinction is between a unit's local capability and its obligations to the surrounding system. This does not require consciousness, motivation, or an unrestricted right of self-preservation.

### 5. Autonomy is bounded

A component may select among locally available operations without having permission to redefine the rules governing those operations.

| Concept | Meaning in engineering |
|---|---|
| Capability | What the component is technically able to perform. |
| Autonomy | The scope of decisions it can make without further coordination. |
| Authority | The operations it is permitted to perform under governing policy. |
| Responsibility | The obligations assigned to or accepted by the component. |

These are analytical distinctions, not a standardized holon schema. A motor controller may autonomously regulate speed inside an approved envelope. That autonomy does not grant it permission to change the envelope, authorize itself, or control unrelated equipment.

### 6. Hierarchy, heterarchy, and holarchy

A hierarchy organizes relationships by levels. A heterarchy permits peer relationships without requiring all decisions to follow a single superior-subordinate chain. A holonic architecture can combine nested organization with coordination among relatively autonomous units.

```text
Hierarchy          Peer coordination      Combined example

    A                 A --- B                  System
   / \                 \   /                  /      \
  B   C                  C                 Unit A --- Unit B
                                              |          |
                                          Components  Components
```

The arrangements are illustrative, not interchangeable definitions. The engineering problem is to specify which relationships exist, what information crosses them, and what authority accompanies a particular interaction.

### 7. Established engineering precedent: holonic manufacturing

Holonic design has been applied to manufacturing control. The PROSA reference architecture, published by Van Brussel and colleagues in 1998, organizes manufacturing around resource, product, and order holons, with optional staff holons providing expertise.[2][3]

A resource holon represents production capability; a product holon supplies knowledge about a product; an order holon manages an assigned production objective. Staff holons assist the basic types. The architecture separates structural organization from control strategies and supports aggregation and specialization.[3]

This precedent illustrates how reusable units can coordinate without placing every operational detail in a single controller. It does not establish that such an arrangement is secure against compromised participants, that all holons are trustworthy, or that a particular design will recover correctly after a fault.

### 8. From decomposition to assurance

Decomposition identifies units and relationships. Assurance asks whether the properties claimed for those units are supported by evidence.

A useful engineering distinction is between the following views of the same system:

| View | Describes |
|---|---|
| Structural | Constituents, composition, boundaries. |
| Functional | Operations, uses, dependencies, outcomes. |
| Informational | Messages, observations, references, evidence. |
| Governance | Permission, prohibition, responsibility, revocation. |
| Lifecycle | Creation, change, isolation, replacement, recovery. |

This table is an explanatory synthesis for the transition into our work, not a taxonomy attributed to Koestler or PROSA.

---

## Part III — Our work

### 9. m.A.R.S.: the governing research problem

The [m.A.R.S. framework](https://github.com/mars-arx/mars-arx) concerns data integrity, trustworthy recovery, and continuity of evidence when confidence in a machine has been lost. Its proposed architecture places critical configuration, observation, and recovery mechanisms outside the governed machine.[4]

Our work therefore starts from a different question than efficient cooperation alone:

**How do we describe and govern a system of constituent units when none can be accepted as inherently trustworthy?**

We distinguish the unit from its description, its statements from independent evidence, and the persistence of information from the persistence of operational authority.

### 10. Holoquary: from holonic description to computation

[Computational composition](research/holoquary/README.md) · [Logic and knowledge](research/holoquary/logic-and-knowledge.md) · [Qualification](research/holoquary/qualification.md)

Holoquary is an earlier m.A.R.S. research line, with surviving source artifacts dated October 2, 2026. It investigates the composition of computational holons, including deterministic logical and numerical kernels, typed interfaces, bounded evaluation, supervisory proposals and observation. The later November 22 SHSS research also uses Holoquary for logical compositions of holons and their references.[9][10]

A holon can be described individually; a Holoquary concerns how holons are brought into a composition that can be evaluated, coordinated or reconstituted. This is a working explanatory distinction, not a locked universal type definition. The historical decision register explicitly leaves a complete cross-project definition open.

```text
Holon                  Individual constituent
   |
   +-- typed inputs
   +-- bounded computation
   +-- outputs and status
   +-- scoped observation

Holoquary              Composition and relationships
   |
   +-- member references
   +-- computational dependencies
   +-- coordination / synchronization (where specified)
   +-- composition-level evaluation or reconstruction
```

The term is not introduced here as a synonym for holarchy. A holarchy is the broader organizational concept; Holoquary is our research-specific construct. Nor is a Holoquary necessarily a physically co-resident container. The November research expressly separates logical membership, execution residency and the physical machine.

#### The computational research lineage

The recovered October archive retains historical descriptions of the following developments. These are source-reported hosted prototype results or design candidates, not a claim of production or physical qualification.[9]

| Stage | Research contribution |
|---|---|
| v0.1–v0.2 | Static strong-Kleene NAND directed acyclic graph, XOR, optional caller-owned LESSONS and bounded fixed-point inference. |
| v0.3–v0.4 | Proposed separate computation, control and evidence planes; typed neural/logic integration and validation-only deterministic control. |
| v0.5–v0.6 | Candidate lesson feedback, bounded pure-operation reevaluation and a pure NAND-DAG recursive evaluator with memoization. Experimental neural imitation is not demonstrated general intelligence. |
| v0.7–v0.8 | Typed ports, snapshot and generation checks, flexibility and composite computation. |
| v0.9–v1.1 | Separate numerical and logical domains, higher functions and the BLOCK7 structural seven-state substrate. |
| v1.2–v1.3 | Separated records, explicit possible-value sets, normalized nonrecursive higher functions and bounded volatile state transactions. |

The earlier pure-logic recursive evaluator is not a general mixed neural/logical recursive runtime. The v1.3 addition explicitly does not introduce new recursion or transport integration.

One practical benefit under investigation is avoiding repeated work. The v0.6 pure NAND-DAG evaluator used fan-out memoization: shared subgraphs could be evaluated once per call and their result reused. This is a bounded computational mechanism, not a proof that arbitrary holonic compositions eliminate redundant work or outperform other architectures.

#### Preserve logical truth, knowledge and execution status separately

The historical Holoquary logic uses three strong-Kleene truth values. A public interface may report four outcomes (`TRUE`, `FALSE`, `UNKNOWN`, `ERROR`), but `ERROR` is not a fourth internal truth value. The recovered v1.3 contract further distinguishes exact logical UNKNOWN from uncertainty about which definite truth value applies.[9]

| Concept | Meaning in the recovered design |
|---|---|
| Exact logical UNKNOWN | A defined symbol in the selected three-valued logic. |
| Possible-value set `{FALSE,TRUE}` | Epistemic uncertainty between definite logical values. |
| Empty possibility set | Contradiction; not numeric zero or exact logical UNKNOWN. |
| Execution failure | Separate status; cannot be erased by an unselected branch or a logically annihilating FALSE. |
| Origin metadata | Describes record origin; not independent authentication or a grant of authority. |

For example, if a single value is either 0 or 1, it cannot satisfy both `value >= 1` and `value <= 0`. A naive combination of two independently derived possible-value sets can admit an impossible result. The v1.3 inclusive BETWEEN operator retains the same value completion across both comparisons. It does not solve arbitrary correlation between distinct input records or graph nodes.

This is an early concrete example of the distinction that later matters to Lattice and Barrier Wall: a computed result is not the same as knowledge of an external fact, and neither is an execution permission.

### 11. Observation, supervision and bounded state

The October Holoquary controller design explicitly distinguishes access, ingestion and update authority. A parent may have a scoped view of subordinate state without ingesting every subordinate parameter on every decision, and observing a value does not grant the right to modify it. The design also separates neural proposals from deterministic admission and independent evidence checks.[9]

```text
Subordinate computational holons
       |
       +-- outputs / status / observations
       v
Scoped state views ---------> Evidence checks
       |                           |
       v                           v
Supervisor proposal         Candidate lesson assessment
       |
       v
Deterministic control gate
       |
       +-- bounded permitted action, or refusal
```

This diagram is an explanatory restatement of the v0.3 research candidate. It does not assert an integrated, independently attested supervisor. The v0.4 mixed logic/neural slice used preconfigured neural selectors and a validation-only gate. Later experiments did not establish a general learned supervisor or trustworthy autonomous lesson admission.

LESSONS is optional and scope-bound. The v0.2 prototype reports bounded inference over caller-supplied facts and rules. Candidate lessons and admission decisions are not automatically external truth. QUICK remains distinct from extended mechanisms; optional sophistication does not make failure observation optional.

The v1.3 state transaction contract stages operations on one to four caller-owned cells, checks expected generations, rejects duplicate instances and invalid inputs, then commits on success. Its documented all-or-nothing behavior is limited to the single-threaded, valid-pointer, non-aliasing preconditions. Receipts are local records, not authentication or authorization; there is no crash-atomic persistent journal, shared-memory race protection or verified hardware fault tolerance.[9]

The architectural connection to the subsequent m.A.R.S. work is that internal evaluation and control can remain useful without being elevated into independent proof. The trusted boundary must establish its own evidence and permission conditions.

### 12. SHSS: composition, synchronization and reconstitution

[SHSS research](research/shss/README.md) · [Candidate proof obligations](research/shss/proof-obligations.md)

The November 22 SHSS research notes record a human-specified architecture in which an array object may be an element, holon or Holoquary. Holons negotiate exchanges and composition changes, and larger arrays may produce Holoquaries that reference holons. Ordering and compositional sorting are both contemplated. Rejection is bidirectional; failing holons may be rejected and their cargo reconstituted from memory. Each holon retains a pre-creation fallback, with restart from the original backup as a final recovery path.[10]

The human-specified hive rule is particularly important: **in hive mode, actions can occur only on synchronization.** The synchronization domain, admission mechanism and meaning of the other named modes remain unresolved. No semantics are invented for the source's `autonomous` and `autistic` modes.

```text
Logical composition                      Execution placement

Holoquary-First                           Machine-First
  +-- reference -> Holon-Alpha --------->   active Alpha
  +-- reference -> Holon-Bravo ----+      Machine-Second
                                  +---->   active Bravo
Holoquary-Second                         
  +-- reference -> Holon-Charlie ------>   active Charlie
```

Illustrative placement only. Membership does not establish execution permission or require a common machine. A replacement execution instance may preserve a logical identity, subject to validation. Exclusion changes membership; reconstitution may preserve it.

Recovery also cannot be restricted mechanically to the containment tree. If one holon transfers cargo to another and subsequently fails, restoring its earlier state without reconciling the transfer may duplicate the cargo. The SHSS notes distinguish the recovery dependency graph from composition references, search-region ancestry and execution placement. They propose proof obligations for cargo conservation, causal closure, reference integrity, synchronized action and preventing stale instances from regaining commit authority. These remain research obligations, not proven results.[10]

The SHSS priorities are correctness, resource efficiency and robustness under pressure; speed is diagnostic. The source explicitly claims neither novelty nor an implemented or mathematically proven SHSS system.

---

### 13. Lattice: universal holonic representation

[Lattice research](research/lattice/README.md) · [Decomposition](research/decomposition/README.md)

The Lattice decomposition research begins with everyday distinctions: what a person says about themselves, what they display, what remains hidden, and what another person can establish through observation. It then generalizes those questions beyond people to objects, processes, and software threads.[5]

The objective is a generic representation that does not require each domain to invent a separate model of identity, composition, use, and observation.

Four recurring lenses appear in the research:

| Lens | Concern |
|---|---|
| Being | The entity and its constitution. |
| Belief | What is accepted or represented as true by an attributed source. |
| Understanding | The interpretation or relationships established from information. |
| Observation | What an observer actually detects within a specified scope. |

These lenses are neither mandatory psychological faculties nor sequential execution stages. For a mechanical object, an attributed machine-state assertion may be appropriate where a personal belief is not.

### 14. Observation before interpretation

[Observation and concealment](theory/observation/README.md) · [Relations and interrogatives](theory/relationships/README.md)

The research distinguishes a manifestation from its reception and interpretation.

```text
Subject
  |
  +-- Statement --------------------> Recorded statement
  |
  +-- Observable manifestation -----> Recorded observation
                                              |
                                              v
                                     Evidence assessment
```

The arrows show separate evidence paths, not an implemented protocol. Independent observation must be established by the observation arrangement; drawing a separate arrow does not prove independence.

| Condition | What it establishes | What it does not establish |
|---|---|---|
| Said | A statement was expressed. | The statement is true. |
| Displayed | A manifestation was exposed. | Anyone detected it. |
| Observable | Detection is possible under specified conditions. | Detection occurred. |
| Observed | An observer detected or recorded something. | Its interpretation is correct. |
| Not observed | Observation was not established in scope. | Absence or deliberate concealment. |
| Withheld | Evidence supports a disclosure restriction. | The concealed content or its significance. |
| Inaccessible | The specified observer lacks access. | Nonexistence. |
| Unknown | Available evidence is insufficient. | Falsehood. |

Privacy and secrecy are not equivalent to deception. An observer's lack of access cannot be converted into evidence of misconduct. Conversely, a persuasive self-description does not establish authenticity.

### 15. Self, structure, and context

[Identity and lineage](theory/identity/README.md) · [Universal construct](research/lattice/construct.md) · [References and safeguards](research/lattice/references-and-safeguards.md)

The Lattice research separates the underlying entity from the different roles and descriptions it may acquire. A person can act as a customer in one context and a supervisor in another. Changing roles need not create a new person. A process can change its assigned work without necessarily changing its underlying execution identity.

The user-directed block structure is:

```text
construct
  +-- block-0
  |     +-- self
  |     |     +-- ego
  |     |     +-- core
  |     |     +-- identification
  |     +-- structure
  |           +-- use
  |
  +-- intermediate blocks (as required)
  +-- block-(N-2): arbitrary data
  +-- block-(N-1): cry-ref
  +-- block-N:     cry-ref-data
```

| Construct | Current research meaning |
|---|---|
| `ego` | Self-identification, protected information, self-assessed value. |
| `core` | Lineage and foundational continuity. |
| `identification` | Contextual designation and external identification. |
| `structure` | Constituents, relationships, boundaries, and descriptive properties. |
| `use` | Use, purpose, reason, cause, necessity, and associated relations. |
| `cry-ref` | Reference matching and lock association metadata. |
| `cry-ref-data` | Referenced data, separate from the reference registry. |

Double referencing is intended to support context substitution without rewriting the descriptive structure. The current specimen uses a context selector and an item selector; whether this is sufficient for the intended double-reference semantics remains unresolved.

The design prohibits JSON null values and uses explicit typed sentinels for unresolved conditions. The exact sentinel vocabulary and immutability semantics are still research questions.

The block names above preserve the source terminology rather than silently renaming existing fields.

### 16. Knowing one's value without self-authorizing

[Authority](theory/authority/README.md)

A service can be necessary to a mission under specific conditions. Its necessity can affect prioritization, dependency assessment, and recovery planning. It does not justify granting that service unlimited authority over its own existence.

For example, a compromised observation service may have to be isolated and replaced precisely because observation is critical to the mission.

The distinction is between preserving a responsibility or function and preserving a particular implementation or running instance. Self-assessed criticality is an assertion to evaluate, not a grant of authority.[5]

### 17. Barrier Wall: governing the boundary

[Boundary architecture](architecture/barrier-wall/README.md) · [Independent trust and observation](architecture/independent-trust/README.md)

[Barrier Wall](https://github.com/mars-arx/Barrier-Wall) rejects the model of a trusted interior enclosed by a single defensive perimeter. Its documented design uses layered, asymmetric, overlapping, directional and read-only boundaries, with separately evaluated evidence and restricted state transitions.[6]

```text
Governed cell
  |
  +-- Statement evidence ----+
  |                          |
  +-- Observed state --------+--> Independent assessment
                                      |
                                      v
                               Narrowing sidecar
                                      |
                          No objection / Tighten / Hold
```

The documented narrowing sidecar may object, restrict an envelope, or place a protective hold. It has no `ALLOW` disposition. Other governing mechanisms determine whether advancement is authorized.[7]

The published architecture distinguishes primary observation by Cerberus, a separately qualified backup role for Minerva, and external trust references with no operational execution rights. These are architectural responsibilities, not proof that physical failure-domain independence has been achieved.

Several published constitutional invariants capture the relationship between observation and authority:

```text
basic stance root able === disabled
Root of Trust != Root Authority
Self-Attestation != Independence
Internal Consistency != Authenticity
Absence of Veto != Authorization
Recovery != Reinstatement
```

The architecture also separates signature validity, current identity, message admissibility, observation truth, and authorized execution. Each requires its own evaluation.[6][7]

### 18. Barrier-Maze: arrangements of boundaries

[Governed traversal](architecture/barrier-maze/README.md)

[Barrier-Maze](https://github.com/mars-arx/Barrier-Maze) is defined as a configuration of Barrier Walls with either an accepted or no accepted means of traversal.[8]

A maze is not merely a collection of obstacles. In this research context, the accepted relationship between a source, a boundary, and a destination matters as much as the existence of a route.

```text
+--------+    +---------+    +--------+
| Cell A |--->| Barrier |--->| Cell B |
+--------+    +---------+    +--------+
                   |
                   +-- Traversal subject to acceptance
```

This is an illustration of the published definition, not a maze routing algorithm or a claim of implemented dynamic path selection.

### 19. Recovery as continuity rather than blanket reinstatement

[Continuity](theory/continuity/README.md) · [Reconfiguration](architecture/reconfiguration/README.md) · [Recovery](architecture/recovery/README.md)

The m.A.R.S. introduction describes preserving original evidence, recording transformations, and independently validating reconstructed information before it receives operational authority.[4] Barrier Wall further specifies post-recovery hold and persistence of undischarged vetoes.[7]

```text
Preserved source evidence
            |
            v
Separate working reconstruction
            |
            v
Independent validation
            |
            v
Post-recovery hold / governed acceptance
```

The exact original running instance need not survive for its verified information or obligations to survive. A successful copy alone does not establish restorability, authenticity, or permission to execute. Recovery is a governed transition, not a shortcut around the original controls.

### 20. Architectural synthesis

The following is an explanatory view of how the research areas complement one another. It is not a repository dependency graph or a released integration specification.

```text
m.A.R.S. research
  |
  +-- Holoquary
  |     Compose and evaluate computational holons
  |     SHSS: reference-based membership and reconstitution
  |
  +-- Decomposition / Lattice
  |     Describe units, continuity, context, relationships
  |
  +-- Observation
  |     Distinguish statements, manifestations, evidence
  |
  +-- Barrier Wall
  |     Govern boundaries and sensitive transitions
  |
  +-- Barrier-Maze
  |     Describe arrangements and accepted traversal
  |
  +-- Recovery
        Preserve evidence, reconstruct, validate, govern return
```

The resulting architectural question is not simply whether a holon can function, but whether its identity, relations, evidence, and authority can be evaluated without accepting its own assertions as their sole proof.

---

## Part IV — Research and qualification

### 21. Present standing

| Research area | Established standing in the consulted sources |
|---|---|
| Holonic theory | Historical conceptual framework and established engineering literature. |
| Holoquary v1.3 | October 2 C99 candidate; recovered archive internally checksum-consistent; historical hosted tests reported, not rerun. |
| SHSS | Human-directed composition and sorting research; proposed invariants and counterexamples, not implemented or proven. |
| Lattice | Research consolidation and structurally checked empty JSON specimen. |
| Barrier Wall | Public architecture, formal models, and simulation-first reference implementation. |
| Barrier-Maze | Published conceptual definition. |
| Complete m.A.R.S. physical architecture | Proposed; qualification is component-specific. |

The Lattice specimen reports 73 double-reference occurrences and corresponding slots, but no verified locks, no populated subject payloads, and an unbound active context. Its runtime resolver, safe-copy, backup, and recovery services are not established implementations.[5]

Barrier Wall explicitly leaves physical independence, physical containment, and hardware write-protection qualification open. Simulation qualification must not be mistaken for physical qualification.[6]

### 22. Open research boundaries

Before an integrated holonic assurance system can be claimed, the research must settle reference resolution and locking, identity continuity and immutability, observer-relative disclosure, sentinel semantics, bounded authorization, and independently witnessed recovery. The requirements for physical qualification remain separate from software model checking.

The Lattice vocabulary also includes short source-defined names (`ego`, `core`, `self`, `use`). The Barrier Wall charter requires native names of at least five characters. This draft preserves the original schema labels and records the discrepancy for explicit resolution rather than imposing a migration.[5][6]

No source establishes that Holoquary, Lattice and Barrier Wall share an implemented integrated runtime or that the complete architecture has been implemented. The cross-project placement and diagrams in this document are explanatory synthesis, not new canonical interfaces. No executable source was run during the initial documentation population or this README revision. The repository contains research documentation, not an integrated executable. The original internal archives and JSON specimen remain separately preserved.

#### Holoquary archive recovery and evidence ceiling

The Library copy of `holoquary_nonrecursive_v1_3_source.zip` is dated October 2, 2026. It was reopened directly, rather than substituting the November 8 reconstructed v1.3 candidate. The archive contains 158 regular file entries: 157 manifest-covered files and the manifest itself. All 157 SHA-256 entries match their archived bytes; ZIP CRC verification found no bad member. The SHA-256 of the complete retrieved ZIP is:

```text
c0a111eef7fa49c12eba954665083541660515fee585e61c580e368c0c998414
```

This establishes the retrieved package's internal integrity, not independently authenticated authorship, historical byte identity against an external trusted digest, or correctness of its programs. The October 2 test report records 857,664 assertions for the new nonrecursive module, successful GCC and Clang functional suites, and targeted sanitizer coverage in a Linux x86-64 hosted environment. Its combined baseline invocation timed out during neural test compilation; standalone checks were subsequently reported separately. The full inherited sanitizer target was not run in that pass. No tests were rerun for this README revision. The November 8 reconstruction has its own separately reported 187,861 assertions and must not inherit the October count.[9][11]

## Repository guide

The initial population is organized by subject rather than by runtime dependencies. Every document below is a research exposition or register; none establishes a new canonical implementation contract by its presence in Git.

| Area | Documents |
|---|---|
| Fundamentals | [Terminology register](fundamentals/terminology.md) |
| Theory | [Observation](theory/observation/README.md) · [Identity](theory/identity/README.md) · [Relationships](theory/relationships/README.md) · [Authority](theory/authority/README.md) · [Continuity](theory/continuity/README.md) |
| Holoquary | [Overview and development lineage](research/holoquary/README.md) · [Logic, data and knowledge](research/holoquary/logic-and-knowledge.md) · [Historical qualification](research/holoquary/qualification.md) |
| SHSS | [Composition and sorting](research/shss/README.md) · [Proof obligations and counterexamples](research/shss/proof-obligations.md) |
| Lattice | [Universal representation](research/lattice/README.md) · [Block-encoded construct](research/lattice/construct.md) · [References and safeguards](research/lattice/references-and-safeguards.md) |
| Decomposition | [Research relationship map](research/decomposition/README.md) |
| Architecture | [Barrier Wall](architecture/barrier-wall/README.md) · [Barrier-Maze](architecture/barrier-maze/README.md) · [Independent trust](architecture/independent-trust/README.md) · [Reconfiguration](architecture/reconfiguration/README.md) · [Recovery](architecture/recovery/README.md) |
| Governance and evidence | [Research governance](governance/README.md) · [Source provenance register](references/provenance.md) |

### Research continuation

The next research phase is formalization, not a claim of completed architecture. The unresolved work is to establish minimum descriptive requirements, composition and observer-relative semantics, typed relationships, identity continuity, reference binding, bounded authority and independently validated recovery. These are research questions rather than adopted designs. See the source-specific open questions in the linked documents.

## References

### Historical and engineering literature

1. Arthur Koestler, *The Ghost in the Machine* (1967); and [Some general properties of self-regulating open hierarchic order (1969)](https://www.panarchy.org/koestler/holon.1969.html), reproduced text, particularly sections 1, 3 and 4.
2. H. Van Brussel, J. Wyns, P. Valckenaers, L. Bongaerts and P. Peeters, [Reference architecture for holonic manufacturing systems: PROSA](https://www.sciencedirect.com/science/article/pii/S016636159800102X), *Computers in Industry* (1998).
3. KU Leuven, Division of Production Engineering, Machine Design and Automation, [The PROSA reference architecture](https://www.mech.kuleuven.be/en/pma/research/MACC/research/prosaresearch) and [Overview](https://www.mech.kuleuven.be/en/pma/research/MACC/research/prosaresearch/Overview).

### Our research sources

4. [m.A.R.S. framework introduction](https://github.com/mars-arx/mars-arx/blob/main/README.md) and [project website](https://mars-arx.github.io/).
5. *Lattice — Comprehensive Conversation Redux*, 2026-12-04, supplied research document `Lattice_Complete_Conversation_Redux_2026-12-04.md`, sections 1, 4, 7–13 and Appendix B. Internal research source; no public link asserted.
6. [Barrier Wall — Public Technical Disclosure & Reference Architecture](https://github.com/mars-arx/Barrier-Wall/blob/main/README.md) and [Master Design Charter](https://github.com/mars-arx/Barrier-Wall/blob/main/docs/00_MASTER_DESIGN_CHARTER.md).
7. [Barrier Wall Independent Design Spine](https://github.com/mars-arx/Barrier-Wall/blob/main/docs/02_INDEPENDENT_DESIGN_SPINE.md).
8. [Barrier-Maze definition](https://github.com/mars-arx/Barrier-Maze/blob/main/README.md).
9. *Holoquary v1.3 — Normalized nonrecursive higher functions and state (candidate)*, October 2, 2026. Reopened internal archive `holoquary_nonrecursive_v1_3_source.zip`: `README.md`, `MANIFEST_SHA256.txt`, `docs/V13_FUNCTION_CONTRACT.md`, `docs/V13_TEST_REPORT.md`, and `reference/holoquary_controller_docs_v0_3/README.md` and `DECISIONS.md`. Contains predecessor descriptions and preserved source kernels. Direction authority: m.A.R.S.; assistant-generated candidate implementation. No public link asserted.
10. *SHSS Research Notes — Investigation 004*, November 22, 2026, `SHSS_Research_Notes_004.md`. Human-origin research with machine assistance; human-specified architecture, investigations N-015 through N-027, provisional state machine, proof obligations and counterexamples. Internal source.
11. *Holoquary v1.3 — RECONSTITUTED nonrecursive baseline*, November 8, 2026, `README(20261108-164110).md`. Separate reconstruction record; the prior source was unavailable in its active runtime. Internal source; not a substitute for the recovered October archive.

---

**Research posture:** Describe the constituent. Distinguish the observation. Preserve the evidence. Constrain the authority. Establish continuity independently.
