# Holoquary qualification record

**Status:** Historical report summary. No fresh executable tests performed in this tranche.

## October 2, 2026 original v1.3

The historical V13_TEST_REPORT.md records the following Linux x86-64 hosted C99 results:

| Test profile | Reported result |
|---|---|
| GCC functions target | 857,664 assertions passed |
| GCC inherited functional target plus new suite | PASS |
| Clang inherited functional target plus new suite | PASS |
| GCC targeted undefined/bounds sanitizer | 857,664 assertions passed |
| GCC and Clang freestanding host relocatable objects | No unresolved symbols reported |

The repeated assertion count is not summed into a claim of unique tests. No physical board execution occurred.

The combined baseline invocation timed out during standalone neural test compilation. The two full functional targets had already completed; standalone logic, LESSONS and neural gradient checks were subsequently reported separately. The full inherited sanitizer target was not run in this pass.

The historical report records 144 unchanged inherited non-manifest files from v1.2; Makefile, README and two TODO files were amended. These are historical source-comparison claims, not a new byte comparison.

## November 8, 2026 reconstruction

The separately recovered reconstruction README reports 187,861 assertions for the reconstituted v1.3 suite under GCC and Clang, targeted GCC sanitizer success and inherited functional success. Its source was rebuilt from preserved v1.2 and surviving v1.3 documents. It explicitly does not claim byte-identical recovery.

Do not substitute this result for the October result or describe either as independently attested production software.

## Archive custody

The original October ZIP was subsequently retrieved from the Library and its internal manifest was reported checked in the preceding recovery tranche: 157 matching entries, 158 files including the manifest. See the [provenance register](../../references/provenance.md).

## Open qualification boundaries

No secure identity, independent trust proof, authenticated persistent history, general symbolic correlation, concurrent atomicity, durable storage, physical deployment or general mixed recursive runtime is established by these results.
