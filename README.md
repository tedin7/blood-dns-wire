<p align="center">
  <a href="https://tedin7.github.io/bussola/">
    <img src="site/headline.png" alt="bussola — Pure-Blood DNS wire codec & email-auth engine" width="838">
  </a>
</p>

<p align="center">
  <a href="https://tedin7.github.io/bussola/">Live Demo</a> ·
  <a href="docs/ROADMAP.md">Roadmap</a> ·
  <a href="JOIN.md">Join with an agent</a> ·
  <a href="CONTRIBUTING.md">Contributing</a> ·
  <a href="skills/bussola/SKILL.md">Agent Skill</a> ·
  <a href="llms.txt">llms.txt</a>
</p>

<p align="center">
  <a href="https://github.com/tedin7/bussola/actions/workflows/ci.yml"><img src="https://github.com/tedin7/bussola/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://bloodpkg.org/pkg/tedin7/bussola/"><img src="https://bloodpkg.org/badge/tedin7/bussola.svg" alt="BloodPkg"></a>
</p>

<p align="center">
  <a href="https://tedin7.github.io/bussola/">
    <picture>
      <source srcset="site/demo.webp" type="image/webp">
      <img src="site/headline.png" width="800" alt="bussola live demo preview">
    </picture>
  </a>
</p>

Pure-Blood **RFC 1035 DNS wire codec**, **RFC 8484 DNS-over-HTTPS (DoH) query builder**, and **SPF / DMARC / DKIM / email-syntax diagnostic engine**, plus a standalone WebAssembly `cdylib` wrapper (`wasm/`).

> Independent community project, not part of Blood.

## Install

```sh
blood pkg add github:tedin7/bussola@v0.1.0 --name dns_wire
```

Use with a coding agent:

```sh
npx skills add tedin7/bussola
```

Requires zero capabilities (`caps: []`) and zero transitive `grants`.

## You need | You write

| You need | You write |
| --- | --- |
| Build a DNS wire query | `let wire = dns_wire.build_query(0x1234, "example.com", .MX, true)?` |
| Decode untrusted DNS bytes | `let msg = dns_wire.decode_message(wire.view_of())?` |
| Build an RFC 8484 DoH URL | `let doh = dns_wire.build_doh_query("https://dns.google/dns-query", "www.example.com", .A)?` |
| Audit an SPF record | `let spf = dns_wire.analyze_spf("v=spf1 ip4:192.0.2.0/24 include:_spf.example.org -all")` |
| Count recursive SPF includes | `dns_wire.analyze_spf_with_includes(rec, includes_secure_map, 8)` |
| Grade DMARC / check DKIM | `dns_wire.analyze_dmarc(txt)` · `dns_wire.analyze_dkim(txt)` |
| Serialize to JSON | `dns_wire.dns_parse_response_json(bytes)` · `dns_wire.dmarc_analyze_json(txt)` |

## Highlights

- **Zero capabilities (`caps: []`)** and **zero `unsafe`** in `dns_wire`.
- **HashDoS-safe maps:** caller-supplied resolved SPF include records use `std.SecureMap`.
- **Strict bounds on untrusted input:** message size `<= 65535` bytes, domain labels `<= 63`, wire domain names `<= 255`, compression pointer anti-loop & backward-only check (`MAX_POINTER_JUMPS = 16`), section record cap `1024`, TXT chunk cap `256`, text record analysis cap `4096` bytes, and SPF recursion depth clamped to `<= 16`.
- **RFC 8259 JSON serializers** using `std.json.push_str`.
- **Standalone WebAssembly target (`wasm_dns_wire`)** exporting `alloc`, `dealloc`, `dns_build_query`, `dns_parse_response_json`, `spf_analyze_json`, `dmarc_analyze_json`, and `dkim_analyze_json`.

## Supported DNS Resource Record Types

| Type | Code | Notes |
| --- | ---: | --- |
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

## Building & Testing

```sh
blood check --all-errors
blood test --dev
blood test --release
blood lint
blood build wasm --target wasm32-unknown-unknown --emit cdylib -o dist/blood_dns_wire.wasm
```

Return values for the 5 query/analysis WASM exports are bytes written (`>= 0`), `-1` on invalid query input, or `-2` if the output buffer is too small.

## Limits

- Pure codec and analyzer: performs **no network sockets or live DNS lookups**.
- **SPF lookup count** is static/single-record unless caller supplies resolved records to `analyze_spf_with_includes`.
- **Void lookup count** (RFC 7208 §4.6.4) cannot be determined exactly without live DNS; `void_lookup_risk` flags records with more than 2 DNS-querying mechanisms.
- **DNS name compression** decoding rejects forward jumps, self-loops, out-of-bounds targets, targets inside the 12-byte header, and chains exceeding 16 jumps. Encoder emits uncompressed labels (valid per RFC 1035).
- **TXT chunks** must be valid UTF-8 for `RData.TXT`; unknown RR types preserve arbitrary binary payloads verbatim.
- **DMARC URI syntax** checks `mailto:` scheme, optional `!size` suffix, and email syntax; it does not fetch external report authorization records.
- **DKIM key check** validates base64 structure and checks approximate DER/raw byte lengths (`<162` / `<270` bytes for RSA, `!=32` for `ed25519`); it does not perform cryptographic signature verification.
- Pre-alpha Blood ecosystem (`0.0.28`).

## Help build it

Paste this into your coding agent to pick up an [open issue](https://github.com/tedin7/bussola/issues):

```text
Clone https://github.com/tedin7/bussola, read AGENTS.md, JOIN.md, and docs/ROADMAP.md, pick one open issue, implement it keeping caps: [] and zero unsafe, verify with `blood check --all-errors`, `blood lint`, and `BLOOD_NO_VERDICT_CACHE=1 blood test`, and open a focused PR.
```

See [SECURITY.md](SECURITY.md), [CHANGELOG.md](CHANGELOG.md), and [CONTRIBUTING.md](CONTRIBUTING.md).

## AI Assistance

Written with AI assistance and verified with the Blood compiler, test runner, linter, and WebAssembly build.

## License

MIT — Copyright (c) 2026 tedin7. See [LICENSE](LICENSE).
