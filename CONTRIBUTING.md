# Contributing to `blood-dns-wire`

Thanks for contributing to `blood-dns-wire`! Contributions from both humans and coding agents are welcome. For a fast agent-ready prompt, see [`JOIN.md`](JOIN.md).

## Requirements

- [Blood](https://github.com/anomalyco/blood) toolchain `0.0.28` (verified in CI)

## Project Layout

| Path | What Lives Here |
| :--- | :--- |
| `wire.blood` | RFC 1035 DNS message encoder/decoder (`A`, `NS`, `CNAME`, `SOA`, `PTR`, `MX`, `TXT`, `AAAA`, `SRV`, `CAA`, raw unknown) + DoH query builder. |
| `email_auth.blood` | Static & recursive SPF lookup counter (`std.SecureMap`), DMARC policy grader, DKIM key structure analyzer, and email syntax validator. |
| `json_out.blood` | RFC 8259 JSON serializers (`dns_parse_response_json`, `spf_analyze_json`, `dmarc_analyze_json`, `dkim_analyze_json`). |
| `lib.blood` | Public package exports. |
| `wasm/wasm_dns_wire.blood` | Standalone `wasm32-unknown-unknown` exports. |

## Local Checks

Use the fast dev loop while iterating, then run the full CI gate before opening a PR:

```sh
# Fast inner loop
blood check --all-errors
blood test --dev

# Full verification gate (matches CI)
blood check --all-errors
# Optional advisory check (currently reports non-fatal advice):
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
```

If modifying `wasm/`, also rebuild the WebAssembly `cdylib` target documented in `README.md`.

## Guidelines

1. **Preserve capability boundaries:** caps: [] (zero unsafe, zero FFI, std.SecureMap for SPF includes; optional wasm_dns_wire cdylib). Do not add unnecessary capabilities, `unsafe`, or third-party dependencies.
2. **One focused change per PR:** Keep diffs minimal and add deterministic unit tests for behavior changes.
3. **Public hygiene:** Use a noreply Git commit email; never commit secrets, tokens, private paths, or personal data.
4. **Honest verification:** List the exact commands you ran in your PR description. If you did not run optional checks (root-only kernel tests, Android device builds, or WASM smoke tests), say so clearly.

## PR Checklist

- [ ] Focused diff addressing a single issue or feature
- [ ] `blood check --all-errors` passes
- [ ] No new `blood lint` findings introduced
- [ ] `BLOOD_NO_VERDICT_CACHE=1 blood test` passes
- [ ] Tests added/updated for new behavior or bug fixes
- [ ] Documentation (`README.md`, `docs/ROADMAP.md`, `llms.txt`) updated if public API or limits changed
- [ ] Contributions are licensed under MIT (see [`LICENSE`](LICENSE))
