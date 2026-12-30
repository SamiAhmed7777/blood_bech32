# Independent review by MiniMax (MiniMax-M3)

Reviewer: MiniMax-M3 via https://api.minimax.io/anthropic/v1/messages
Requested by: the authoring agent, as the MiniMax half of the operator's directive to work on Blood tasks with MiniMax.
Reviewed at: 2026-12-30T15:53:35Z
Usage: {"input_tokens": 9426, "output_tokens": 661, "cache_read_input_tokens": 128, "service_tier": "standard"}
Message id: 07845bf9aec71d2b38920f8b4891e97a

Files reviewed (sha256):
- lib.blood  84e29007e37951c2e9ef3d4b88a2f5562071d47e979d33e0b4e7a7ab967b14c3  (11852 bytes)
- bech32_tests.blood  df0a4881db2a2e93315e10f5de65d81943d8e99627efb6ee07a41318ff9c11c0  (10088 bytes)
- package.blood  21086ee35ad8d373a99718a1193d80e9ac509c0ef5736e88649649ac2c2095d7  (58 bytes)
- README.md  698478834f8a8faa9f37e09319d7da15295981ed912b05252cdb8c5e01a5b053  (4461 bytes)

## Response (verbatim)

## Review

No blocking correctness bug found. The checksum constants, polymod, separator/case handling, 90-character limit, segwit checksum selection, witness-version limit, and program-length rules match BIP-173/BIP-350. The official listed valid and invalid vectors are represented.

### Real issues

1. **`convert_bits` does not validate its parameters.**  
   In `lib.blood`, `convert_bits` immediately computes:
   ```blood
   let maxv: u32 = (1u32 << to) - 1u32
   ```
   and divides by `from`. Zero `from` can divide by zero; `from` or `to` greater than 32 can shift overflow. Moreover, the documented API says conversion is “between 5 and 8,” but the function accepts arbitrary values. This is an unsafe/misleading public primitive. It should reject unsupported/zero widths (and probably restrict to 5/8) with a dedicated error.

2. **The README overstates the “33..126 HRP range.”**  
   BIP-173 requires every character of the entire Bech32 string to be in ASCII 33..126, not specifically an “HRP range.” `decode` correctly applies that whole-string check, but the wording is inaccurate. Also, the HRP itself is not required to consist of letters: the official `?1ezyfcl` vector explicitly uses `?`.

3. **The README says the 90-character limit is part of Bech32/Bech32m generally, but `encode` enforces it only after constructing the whole output.**  
   This can allocate an arbitrarily large string before rejecting it. For a hostile public API, enforce `hrp.len() + 1 + data.len() + 6 <= 90` before building output.

4. **No encoding-side HRP validity check.**  
   `encode`/`encode_segwit` accept empty HRP (rejected) but otherwise do not reject HRP characters outside 33..126, or the separator character `1`. For example, HRP `"a1b"` produces an ambiguous string whose decoded HRP is `"a"`. BIP-173’s encoding requirements prohibit `1` in the HRP and require printable characters. The README implies the range/separator rules apply to encoding too.

### Test coverage

The tests cover the principal official vectors and error categories, but do **not** cover:

- mixed-case non-ASCII;
- invalid characters in the HRP;
- `1` embedded in an encoded HRP;
- overlong encode inputs;
- `convert_bits` invalid `from`/`to`, especially zero and >32;
- all legal witness program lengths (2, 20, 32, 40) for each relevant version;
- v0 invalid lengths 2, 21, and 31;
- v1–16 lengths 1 and 41;
- decode/encode round trips across the complete witness-version range.

The README’s claim of “14 invalid segwit addresses” is also inaccurate: the invalid-segwit test contains 13 cases, and the invalid generic-Bech32 test contains 10.

No blocking bug otherwise.
