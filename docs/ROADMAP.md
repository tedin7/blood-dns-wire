# Roadmap — `blood-dns-wire`

> Pure-Blood RFC 1035 DNS wire codec, RFC 8484 DoH builder, and SPF/DMARC/DKIM/email-syntax diagnostic engine (plus WebAssembly cdylib).

## What It Does Today

- Zero-capability (`caps: []`), zero-`unsafe` DNS wire codec with anti-loop backward-only compression pointer checks (`MAX_POINTER_JUMPS = 16`).
- Typed round-trip support for 10 standard RR types plus verbatim `RData.Raw` preservation.
- SPF/DMARC/DKIM diagnostics with `std.SecureMap`-backed recursive SPF include counting and standalone `wasm_dns_wire` `cdylib`.

**Capabilities & safety:** caps: [] (zero unsafe, zero FFI, std.SecureMap for SPF includes; optional wasm_dns_wire cdylib)

### Repository Layout

| Path | Responsibility |
| :--- | :--- |
| `wire.blood` | RFC 1035 DNS message encoder/decoder (`A`, `NS`, `CNAME`, `SOA`, `PTR`, `MX`, `TXT`, `AAAA`, `SRV`, `CAA`, raw unknown) + DoH query builder. |
| `email_auth.blood` | Static & recursive SPF lookup counter (`std.SecureMap`), DMARC policy grader, DKIM key structure analyzer, and email syntax validator. |
| `json_out.blood` | RFC 8259 JSON serializers (`dns_parse_response_json`, `spf_analyze_json`, `dmarc_analyze_json`, `dkim_analyze_json`). |
| `lib.blood` | Public package exports. |
| `wasm/wasm_dns_wire.blood` | Standalone `wasm32-unknown-unknown` exports. |

## How We're Expanding It

### Additional DNS RR Types

- Add typed decode/encode support for `TLSA` (DANE), `SSHFP`, `DS`, `HTTPS`/`SVCB`, and `OPT` (EDNS0 pseudo-RR).

### Expanded Email Auth Checks

- Add BIMI (`v=BIMI1`) and MTA-STS (`v=STSv1`) record parsers alongside SPF/DMARC/DKIM.
- Add RFC 7208 edge-case tests (`redirect=`, `exists:`, `exp=`, macros, >10 lookup failures).

### DoH Response Helpers

- Add helper validating echoed question match against a sent DoH query.

## Contributing to This Roadmap

- Pick a scoped task from [open issues](https://github.com/tedin7/blood-dns-wire/issues) or start a thread in [Discussions](https://github.com/tedin7/blood-dns-wire/discussions).
- Coding agents can start immediately via [`JOIN.md`](../JOIN.md).
- See [`CONTRIBUTING.md`](../CONTRIBUTING.md) for local check, lint, and test steps.
