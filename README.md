# blood-dns-wire

[![BloodPkg](https://bloodpkg.org/badge/tedin7/blood-dns-wire.svg)](https://bloodpkg.org/pkg/tedin7/blood-dns-wire/)

[![CI](https://github.com/tedin7/blood-dns-wire/actions/workflows/ci.yml/badge.svg)](https://github.com/tedin7/blood-dns-wire/actions/workflows/ci.yml) &nbsp; [Roadmap](docs/ROADMAP.md) · [Join with an agent](JOIN.md) · [Contributing](CONTRIBUTING.md) · [llms.txt](llms.txt)

Pure-Blood **RFC 1035 DNS wire codec**, **RFC 8484 DNS-over-HTTPS (DoH) query builder**, and **SPF / DMARC / DKIM / email-syntax diagnostic engine**, plus a standalone WebAssembly `cdylib` wrapper (`wasm/`).

> Independent community project, not part of Blood.

## Highlights

- **Zero capabilities (`caps: []`)** on the root `dns_wire` library package.
- **Zero `unsafe`** in `dns_wire`.
- **HashDoS-safe maps:** caller-supplied resolved SPF include records use `std.SecureMap`.
- **Strict bounds on untrusted input:** message size `<= 65535` bytes, domain labels `<= 63` bytes, wire domain names `<= 255` bytes, compression pointer anti-loop & backward-only check with `MAX_POINTER_JUMPS = 16`, section record cap `1024`, TXT chunk cap `256`, text record analysis cap `4096` bytes, and SPF include recursion depth clamped to `<= 16`.
- **RFC 8259 JSON serializers** using `std.json.push_str` for proper escaping of quotes, backslashes, and control characters.
- **Standalone WebAssembly target (`wasm_dns_wire`)** exporting `alloc`, `dealloc`, `dns_build_query`, `dns_parse_response_json`, `spf_analyze_json`, `dmarc_analyze_json`, and `dkim_analyze_json`.

## Supported DNS Resource Record Types

Full typed encode/decode round-trip support:

| Type | Code | Notes |
|---|---:|---|
| `A` | 1 | IPv4 (4 bytes) |
| `NS` | 2 | Compressed/uncompressed domain name |
| `CNAME` | 5 | Compressed/uncompressed domain name |
| `SOA` | 6 | `mname`, `rname`, `serial`, `refresh`, `retry`, `expire`, `minimum` |
| `PTR` | 12 | Compressed/uncompressed domain name |
| `MX` | 15 | `preference` + `exchange` |
| `TXT` | 16 | Multi-chunk character-strings (`<= 255` bytes per chunk) |
| `AAAA` | 28 | IPv6 (16 bytes) + RFC 5952 formatter |
| `SRV` | 33 | `priority`, `weight`, `port`, `target` |
| `CAA` | 257 | `flags`, ASCII alnum `tag`, raw `value` |
| Unknown | any | Preserved verbatim as `RData.Raw { rrtype, data }` |

## Installation

Add from Git (pinned to a tag or full commit SHA):

```sh
blood pkg add github:tedin7/blood-dns-wire@v0.1.0 --name dns_wire
```

Required capabilities for the root library:

- `caps: []` (none)
- `grants`: none

## Usage

### Build and decode a DNS message

```blood
let wire = dns_wire.build_query(0x1234, "example.com", .MX, true)?
let msg = dns_wire.decode_message(wire.view_of())?
let json = dns_wire.dns_parse_response_json(wire.view_of())
```

### Build a DoH (RFC 8484) query

Uses `id = 0` per RFC 8484 §4.1 and unpadded base64url encoding:

```blood
let doh = dns_wire.build_doh_query("https://dns.google/dns-query", "www.example.com", .A)?
// doh.dns_param == "AAABAAABAAAAAAAAA3d3dwdleGFtcGxlA2NvbQAAAQAB"
// doh.get_url   == "https://dns.google/dns-query?dns=AAABAAABAAAAAAAAA3d3dwdleGFtcGxlA2NvbQAAAQAB"
// doh.content_type == "application/dns-message"
```

### SPF, DMARC, DKIM, and email diagnostics

```blood
let spf = dns_wire.analyze_spf("v=spf1 ip4:192.0.2.0/24 include:_spf.example.org a mx -all")
// spf.lookup_count == 3, spf.valid == true

let dmarc = dns_wire.analyze_dmarc("v=DMARC1; p=reject; pct=100; adkim=s; aspf=s; rua=mailto:dmarc@example.com")
// dmarc.grade == "A", dmarc.strength == "strong"

let dkim = dns_wire.analyze_dkim("v=DKIM1; k=ed25519; p=11qYAYKxCrfVS/7TyWQHOg7hcvPapiMlrwIaaPcHURo=")
// dkim.key_type == "ed25519", dkim.key_bytes_len == 32, dkim.revoked == false

let email = dns_wire.validate_email("User.Name+tag@Example.COM")?
// email.local == "User.Name+tag", email.domain == "example.com"
```

### Recursive SPF lookup counting

Pass caller-resolved included SPF records in a `std.SecureMap<str, str>`:

```blood
let report = dns_wire.analyze_spf_with_includes("v=spf1 include:a.example.com -all", includes, 8)
```

### JSON helpers

- `dns_wire.dns_parse_response_json(packet: [u8]) -> str`
- `dns_wire.spf_analyze_json(record: str) -> str`
- `dns_wire.dmarc_analyze_json(record: str) -> str`
- `dns_wire.dkim_analyze_json(record: str) -> str`

## Building & Testing

```sh
blood check --all-errors
blood test --dev
blood test --release
blood lint
```

### WebAssembly build

```sh
mkdir -p dist
blood build wasm --target wasm32-unknown-unknown --emit cdylib -o dist/blood_dns_wire.wasm
```

Exported functions (Blood `cdylib` ABI passes slices as `(ptr, len)`):

- `alloc(len: u32) -> u32`
- `dealloc(ptr: u32, len: u32)`
- `dns_build_query(id: u32, domain_ptr, domain_len, qtype: u32, rd: u32, out_ptr, out_cap) -> i32`
- `dns_parse_response_json(packet_ptr, packet_len, out_ptr, out_cap) -> i32`
- `spf_analyze_json(record_ptr, record_len, out_ptr, out_cap) -> i32`
- `dmarc_analyze_json(record_ptr, record_len, out_ptr, out_cap) -> i32`
- `dkim_analyze_json(record_ptr, record_len, out_ptr, out_cap) -> i32`

Return values for the 5 query/analysis exports are bytes written (`>= 0`), `-1` on invalid query input, or `-2` if the output buffer is too small.

## Limits

- Pure codec and analyzer: performs **no network sockets or live DNS lookups**.
- **SPF lookup count** is static/single-record unless the caller supplies resolved records to `analyze_spf_with_includes`.
- **Void lookup count** (RFC 7208 §4.6.4) cannot be determined exactly without live DNS; `void_lookup_risk` flags records with more than 2 DNS-querying mechanisms.
- **DNS name compression** decoding rejects forward jumps, self-loops, out-of-bounds targets, targets inside the 12-byte header, and chains exceeding 16 jumps. Encoder emits uncompressed labels (valid per RFC 1035).
- **TXT chunks** must be valid UTF-8 for `RData.TXT`; unknown RR types preserve arbitrary binary payloads verbatim.
- **DMARC URI syntax** checks `mailto:` scheme, optional `!size` suffix, and email syntax; it does not fetch external report authorization records.
- **DKIM key check** validates base64 structure and checks approximate DER/raw byte lengths (`<162` / `<270` bytes for RSA, `!=32` for `ed25519`); it does not perform cryptographic signature verification.
- Pre-alpha Blood ecosystem: APIs may evolve before `1.0`.

## AI Assistance

This library, its tests, and this documentation were written with AI assistance and verified with the Blood compiler, test runner, linter, and WebAssembly build.

## License

MIT — Copyright (c) 2026 tedin7. See [LICENSE](LICENSE).
