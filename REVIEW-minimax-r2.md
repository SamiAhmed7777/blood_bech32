# Independent review by MiniMax (MiniMax-M3) — second pass

Reviewer: MiniMax-M3 via https://api.minimax.io/anthropic/v1/messages
Requested by: the authoring agent, as the MiniMax half of the operator's directive to work on Blood tasks with MiniMax.
Reviewed at: 2026-12-30T15:56:36Z
Usage: {"input_tokens": 11269, "output_tokens": 477, "cache_read_input_tokens": 0, "service_tier": "standard"}
Message id: 07845cac6bc01ab4921088d43022f90e

Files reviewed (sha256):
- lib.blood  6dcca56258be0f7c43b1317148d1a6ca51e03ee51559fa078cd0ecfa413676c1  (12387 bytes)
- bech32_tests.blood  557ad6c56aff31828a45035e390a85fa38c91e23f43586fbb5e96ad8e92b5ed1  (13848 bytes)
- package.blood  21086ee35ad8d373a99718a1193d80e9ac509c0ef5736e88649649ac2c2095d7  (58 bytes)
- README.md  1ff6df45dacccf7108f3509ba079b03f56b5c5a20147efc52a6f070b2ea06221  (5078 bytes)

## Response (verbatim)

(a) **Mostly fixed, but not completely.**

- `convert_bits` now rejects widths outside `1..8`; this fixes the divide-by-zero/shift hazards. Tests cover zero and oversized widths.
- `encode` now checks the prospective length before constructing output. That addresses the original “build first, enforce later” issue.
- `encode` validates HRP characters as 33..126 and rejects mixed case.
- README wording is now mostly accurate about printable ASCII applying to the whole string, although the error comment still says “A character…” and the implementation checks the entire input.
- Test coverage is improved substantially, but the README’s test-count claims are inaccurate: it says “12 tests,” “8 valid BIP-350 segwit addresses,” and “13 invalid segwit addresses”; the file contains more vectors/assertions than those numbers imply.

(b) **The separator claim is correct.** `decode` scans backward and uses the *last* `1`, as required. The README’s “a `1` may appear inside the HRP and still round-trip” is correct, subject to the HRP not being empty and the address satisfying checksum/length rules. `encode` itself always emits exactly one separator.

(c) **New correctness bug: HRP matching in `decode_segwit` is case-sensitive.** `decode()` lowercases the entire address, so `decode_segwit("bc", "BC1...")` yields `d.hrp == "bc"`, which is fine. But the supplied HRP is not normalized: `decode_segwit("BC", "bc1...")` rejects with `WrongHrp`, despite BIP-173/BIP-350 allowing all-uppercase or all-lowercase representations of the same HRP. Either normalize the expected HRP consistently or document case-sensitive network matching.

Another issue: `encode` checks HRP byte range before lowercasing, but does not validate data values until after computing the checksum and partially constructing the output. That is not externally incorrect, but it means an invalid data value can cause unnecessary work and the failure is reported as `InvalidChar` with a data index rather than an encode-specific validation error.

There is also a minor README inaccuracy: it says the package implements “8-to-5” conversion, while the API supports arbitrary widths 1..8.
