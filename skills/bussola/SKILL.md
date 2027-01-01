---
name: bussola
description: Use when working with `bussola` (`dns_wire`, tedin7/bussola) — the pure-Blood RFC 1035 DNS wire codec, RFC 8484 DoH query builder, SPF/DMARC/DKIM/email-syntax diagnostic engine, and standalone WebAssembly cdylib.
---

# bussola — Pure-Blood DNS Wire Codec & Email Auth Compass

`bussola` (`dns_wire`, `v0.1.0`) provides zero-capability (`caps: []`), zero-`unsafe` RFC 1035 DNS encoding/decoding, RFC 8484 DoH query building, and SPF/DMARC/DKIM/email-syntax diagnostics, plus a standalone `wasm_dns_wire` `cdylib`.

## Install

```sh
blood pkg add github:tedin7/bussola@v0.1.0 --name dns_wire
```

Required capabilities: `caps: []` (none).

## Inspect Live Signatures

```sh
blood map --sig
```

## Key API (`namespace dns_wire`)

- **Wire & DoH:** `build_query(id, domain, qtype, rd)`, `decode_message(bytes)`, `build_doh_query(endpoint, domain, qtype)` (base64url, `id = 0`)
- **Supported RRs:** `A` (1), `NS` (2), `CNAME` (5), `SOA` (6), `PTR` (12), `MX` (15), `TXT` (16), `AAAA` (28), `SRV` (33), `CAA` (257), plus `RData.Raw` for unknown types
- **Email Auth:** `analyze_spf(record)`, `analyze_spf_with_includes(record, includes_secure_map, max_depth)`, `analyze_dmarc(record)`, `analyze_dkim(record)`, `validate_email(addr)`
- **JSON Output:** `dns_parse_response_json`, `spf_analyze_json`, `dmarc_analyze_json`, `dkim_analyze_json`

## Safety Bounds

- Message `<= 65535` bytes, label `<= 63`, name `<= 255`
- Anti-loop compression pointers: backward-only, outside 12-byte header, `MAX_POINTER_JUMPS = 16`
- Section records `<= 1024`, TXT chunk `<= 256`, text analysis `<= 4096`, SPF depth `<= 16`
- Caller-supplied SPF includes use `std.SecureMap` (HashDoS-safe)

## Verification

1. `blood check --all-errors`
2. `BLOOD_NO_VERDICT_CACHE=1 blood test`
3. `blood lint`
4. `blood build wasm --target wasm32-unknown-unknown --emit cdylib -o dist/blood_dns_wire.wasm`
