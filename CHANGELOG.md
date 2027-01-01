# Changelog

All notable changes to `bussola` (`dns_wire`) are documented in this file.

## [0.1.0] - 2026

### Added
- RFC 1035 DNS wire codec (`wire.blood`) with typed round-trip support for `A`, `NS`, `CNAME`, `SOA`, `PTR`, `MX`, `TXT`, `AAAA`, `SRV`, `CAA`, and verbatim `RData.Raw` preservation.
- Anti-loop backward-only DNS compression pointer checks (`MAX_POINTER_JUMPS = 16`).
- RFC 8484 DNS-over-HTTPS query builder (`build_doh_query`).
- SPF (`analyze_spf`, `analyze_spf_with_includes` with `std.SecureMap`), DMARC (`analyze_dmarc`), DKIM (`analyze_dkim`), and email syntax (`validate_email`) diagnostics (`email_auth.blood`).
- RFC 8259 JSON serializers (`json_out.blood`) and standalone `wasm_dns_wire` `cdylib` (`wasm/`).
- Unit tests, CI workflow, `JOIN.md`, `docs/ROADMAP.md`, `CONTRIBUTING.md`, and `llms.txt`.
