# Logic, data, knowledge and execution

**Status:** Source-grounded explanatory draft. Historical identifiers are retained verbatim.

## Distinct semantic layers

The normalized v1.2 record is described by the historical README as:

```text
HQDRecord
  domain
  data
  knowledge
  execution
  provenance
```

This separates numeric data from knowledge about it, execution outcomes, and attributed origin. It does not by itself authenticate provenance.

Internal strong-Kleene logic has TRUE, FALSE and UNKNOWN. ERROR can appear in a public outcome or diagnostic profile; it is not a fourth internal Kleene truth value. Completion uncertainty is also distinct from a demonstrated failure.

## Knowledge sets

v1.3 distinguishes an exact logical UNKNOWN from an epistemic set containing FALSE and TRUE. The first is a logical symbol, while the second represents unresolved alternatives. A possible-value mask is not a model of arbitrary correlation between separate expressions.

For BLOCK7, the historical source uses all seven possibilities as UNKNOWN and an empty possibility set as contradiction. Neither represents a numerical digit or a failed execution.

## Numeric domains

| Historical profile | Interpretation |
|---|---|
| PURE5 | Five actual radix-five digits: 0 through 4 |
| TERNARY_UE | Three balanced numeric digits and two nonnumeric markers |
| BLOCK7 | User-specified 3–1–3 structural pairs; balanced arithmetic mapping is proposed |

The same storage cardinality does not establish the same numeric algebra. No implicit cross-domain conversion is justified merely by representation size.

## Correlation example

The v1.3 inclusive BETWEEN test retains the same sampled value for both bounds. For an unresolved X in the set {0,1}, the conjunction X >= 1 AND X <= 0 is false for every possible X. Independently choosing a different X for each clause would introduce a spurious true result.

The test addresses local reuse of one value. General symbolic correlation remains unestablished.

## State publication

The v1.3 memory tick supports up to four cells under single-threaded, disjoint-pointer assumptions. Its historical tests cover stale generations, duplicated pointers and instances, invalid writes, overflow, HOLD and uncertain writes.

Failure atomicity within this contract is not proof of concurrent atomicity, crash durability, authenticated identity or permitted external effects. Local receipts do not grant permission.

## Source

October 2, 2026 v1.3 README; v1.2 separation addendum; V13_TEST_REPORT.md.
