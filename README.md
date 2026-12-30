# blood_bech32

Bech32 / Bech32m (BIP173 / BIP350), native segwit address helpers, and BIP21 `bitcoin:` URI parsing and building for Blood.

## Install

```
blood pkg add github:SamiAhmed7777/blood_bech32@v0.1.0
```

Scope note: this package's core is BIP173/BIP350 bech32+bech32m encode/decode; it also ships native-segwit address helpers and BIP21 URI parsing/building as intentional companion features (documented and tested).

```blood
namespace app
// use blood_bech32.encode(...) etc.
```

## API

```blood
@derive(Copy, Eq, Show) pub enum Variant { Bech32, Bech32m }

pub struct DecodeResult { pub hrp: str, pub data: Vec<u8>, pub witness_version: Option<u64>, pub variant: Variant }
pub struct SegwitAddress { pub hrp: str, pub witness_version: u8, pub program: Vec<u8> }
pub struct Uri { pub address: str, pub amount: Option<str>, pub label: Option<str>, pub message: Option<str> }

pub fn encode(hrp: str, data: [u8], variant: Variant) -> str fails { Error }
pub fn decode(s: str) -> DecodeResult fails { Error }
pub fn is_valid(s: str) -> bool
pub fn convert_bits(data: [u8], from: u64, to: u64, pad: bool) -> Vec<u8> fails { Error }

pub fn encode_segwit(hrp: str, witness_version: u8, program: [u8]) -> str fails { Error }
pub fn encode_p2wpkh(hrp: str, hash160: [u8]) -> str fails { Error }
pub fn encode_p2wsh(hrp: str, sha256: [u8]) -> str fails { Error }
pub fn decode_segwit(s: str) -> SegwitAddress fails { Error }
pub fn is_valid_segwit(s: str) -> bool

pub fn parse_uri(s: str) -> Uri fails { Error }
pub fn build_uri(uri: Uri) -> str fails { Error }
```

`decode` accepts all-lowercase or all-uppercase input and reports the checksum variant it detected. `decode_segwit` enforces BIP173/BIP350 rules: HRP in `bc`/`tb`/`bcrt`, witness version 0..16, v0 uses Bech32 and v1+ uses Bech32m, program length 2..40 (v0 must be 20 or 32), zero padding. `parse_uri` handles `bitcoin:` URIs with `amount`, `label`, and `message`; unknown non-`req-` parameters are ignored and `req-` parameters fail.

## Test vectors

- BIP173 valid and invalid Bech32 strings, including the long 83/84-character HRP cases.
- BIP350 valid and invalid Bech32m strings.
- BIP350 native segwit address vectors for witness versions 0, 1, 2, and 16, compared against the scriptPubKey programs from the BIP.
- BIP21 examples from the BIP text (parse then rebuild identically).
- Independent Python cross-computation used for derived values and vector extraction.

## Honest scope

Does NOT do yet: base58/Base58Check or legacy P2PKH/P2SH addresses; BIP32 keys; any scheme other than `bitcoin:` in BIP21; `req-` parameter support (it rejects them rather than implementing them); amount conversion to satoshis (amount is kept as the exact validated decimal string); uppercase output (encode always emits lowercase HRP); BIP21 address validation beyond non-empty ASCII alphanumerics (it does not confirm the address is a valid bech32 or base58 address). `decode`'s `witness_version` is informational only; use `decode_segwit` for strict segwit validation.
