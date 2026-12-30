# blood_bech32

Bech32, Bech32m and native segwit address encoding in pure Blood — BIP-173 and BIP-350, with no
dependencies and no FFI.

This is the address layer under the rest of the Blood stack: `blood_base58` encodes legacy
addresses, `blood_wire` frames P2P messages, `blood_spv` / `blood_chain` / `blood_daemon` validate
headers. `blood_bech32` turns a witness version and program into the `bc1…` / `tb1…` string an
exchange or wallet shows, and back again.

## Install

```
blood pkg add github:SamiAhmed7777/blood_bech32@v0.1.0
```

## What it does

- **Bech32 and Bech32m** (BIP-173, BIP-350): the 5-bit BCH checksum with constants `1` and
  `0x2bc830a3`, the 90-character limit, the 6-character checksum, the case rule (all lower or all
  upper, never mixed), the printable-ASCII rule (every character of the whole string, HRP
  included, must be in 33..126) and the `1` separator. The separator is the **last** `1`, so a
  `1` may appear inside the HRP and still round-trip.
- **Encoding checks too**: `encode` refuses an empty HRP, an HRP character outside 33..126, and an
  input whose total length would exceed 90 before it builds the string.
- **Segwit addresses**: witness version 0 uses Bech32, versions 1..16 use Bech32m; a version and
  checksum variant that disagree is refused (`Error.WrongEncoding`). Program length is checked:
  20 or 32 bytes for version 0, 2..40 bytes otherwise.
- **8↔5 bit conversion** with padding rules on both directions; a group width outside 1..8 is
  refused with `Error.BadWidth`.

## API

| function | what it does |
| --- | --- |
| `encode(hrp, data, enc) -> str` | Encode 5-bit data with the chosen checksum variant. |
| `decode(s) -> Bech32String` | Decode to `{ hrp, data, encoding }`; the variant that verified is reported. |
| `encode_segwit(hrp, version, program) -> str` | Version + program bytes to a native segwit address. |
| `decode_segwit(hrp, addr) -> SegwitAddress` | Address to `{ version, program }`, refusing a wrong HRP or variant. |
| `convert_bits(data, from, to, pad) -> Vec<u8>` | Re-group bits between 5 and 8 with BIP-173 padding rules. |
| `create_checksum(hrp, data, enc) -> [u8; 6]` | The six checksum values. |
| `polymod(values) -> u32`, `hrp_expand(hrp) -> Vec<u8>` | The BCH primitives, exposed for testing. |
| `char_value(b) -> Option<u8>` | A byte to its 0..31 alphabet index. |
| `CHARSET`, `MAX_LEN`, `CHECKSUM_LEN`, `BECH32_CONST`, `BECH32M_CONST` | The BIP constants. |

`Error` carries the reason: `TooLong`, `NoSeparator`, `EmptyHrp`, `OutOfRange`, `MixedCase`,
`InvalidChar`, `TooShort`, `BadChecksum`, `BadWitnessVersion`, `BadProgramLength`, `BadPadding`,
`WrongHrp`, `WrongEncoding`, `BadWidth`.

## Example

```blood
let program = std.enc.hex_decode_vec("751e76e8199196d454941c45d1b3a323f1433bd6")?
let addr = blood_bech32.encode_segwit("bc", 0u8, program)?
// bc1qw508d6qejxtdg4y5r3zarvary0c5xw7kv8f3t4

let back = blood_bech32.decode_segwit("bc", "BC1QW508D6QEJXTDG4Y5R3ZARVARY0C5XW7KV8F3T4")?
// back.version == 0, back.program == the 20 bytes above
```

## Tests

`bech32_tests.blood` (13 tests) runs the official vectors: the 7 valid Bech32 strings and 7 valid
Bech32m strings from BIP-173 / BIP-350, 10 invalid Bech32 strings (out-of-range HRP, too long, no
separator, empty HRP, invalid character, too short, bad checksum, mixed case), the 8 valid
BIP-350 segwit addresses for versions 0..16 with their expected programs, 13 invalid segwit
addresses with the exact error each must raise, an encode round-trip, `convert_bits` round-trip
and width rejections, program-length rules for every legal length (v0: 20/32; v1..16: 2/20/32/40,
refusing 1 and 41), encode refusals (bad HRP character, overlong input, the 90-character edge)
and the `create_checksum` empty-data vector.

```
$ blood check
ok: check
$ BLOOD_NO_VERDICT_CACHE=1 blood test
ok listed=0 picked=13 executed=13 passed=13 failed=0 skipped=0 refused=0
$ blood lint
ok: 0 lint findings
```

## Independent review

MiniMax (model `MiniMax-M3`) reviewed this package twice; both verbatim responses and the sha256
of every file each pass saw are in [REVIEW-minimax.md](REVIEW-minimax.md) (first pass) and
[REVIEW-minimax-r2.md](REVIEW-minimax-r2.md) (second pass).

First pass raised: `convert_bits` accepted widths outside 1..8; README called 33..126 an "HRP
range" instead of a whole-string rule; `encode` built the output before enforcing the 90-character
limit; `encode` did not validate HRP characters; and several test gaps. All fixed: `Error.BadWidth`
is returned for a bad width, the README wording is corrected, `encode` checks the length and the
HRP first, and tests were added for widths, encode refusals, the 90-character edge and program
lengths.

Second pass confirmed those and raised one more, fixed: `decode_segwit` compared the expected HRP
case-sensitively, so `decode_segwit("BC", "bc1…")` failed → the expected HRP is now lower-cased
before comparison, with a test.

## Status: honest scope

- Pure Blood, no dependencies, no FFI.
- Address **encoding** only: it does not hash public keys, does not build scripts, and does not
  validate that a program is a real key hash. It is the string format, not a wallet.
- BIP-350's rule that a witness version 1..16 program must be 2..40 bytes is enforced; the
  special case of a future soft-fork program length is not interpreted.
- Pre-alpha and unaudited.

## Related

- [blood_base58](https://github.com/SamiAhmed7777/blood_base58) — legacy Base58Check addresses
- [blood_wire](https://github.com/SamiAhmed7777/blood_wire) — P2P message framing and codecs
- [blood_spv](https://github.com/SamiAhmed7777/blood_spv) — header parsing and proof-of-work
- [blood_daemon](https://github.com/SamiAhmed7777/blood_daemon) — chain state and header append

## License

MIT — see [LICENSE](LICENSE).
