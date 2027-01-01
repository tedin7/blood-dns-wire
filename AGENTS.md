# AGENTS.md

This is a Blood workspace (`workspace.blood` with root `dns_wire` and `wasm/`).

- Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood map --sig` for exported package signatures.
- Run `blood check --all-errors`, `blood lint`, and `BLOOD_NO_VERDICT_CACHE=1 blood test` after edits.
- Optional WASM check: `blood build wasm --target wasm32-unknown-unknown --emit cdylib -o dist/blood_dns_wire.wasm`.
- Keep `dns_wire` at `caps: []` with zero `unsafe` and zero FFI. Preserve backward-only compression pointer checks (`MAX_POINTER_JUMPS = 16`), all size caps, and `std.SecureMap` for caller-supplied SPF includes.
