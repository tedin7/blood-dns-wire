# Security Policy

## Reporting a Vulnerability

Report security issues privately via GitHub Security Advisories:

https://github.com/tedin7/bussola/security/advisories/new

Include a minimal packet hex dump or SPF/DMARC/DKIM record string and your Blood toolchain version.

## Scope & Safety Model

- `dns_wire` performs zero network I/O (`caps: []`), zero `unsafe`, and zero FFI.
- Compression pointer decoding rejects forward jumps, self-loops, targets inside the 12-byte header, out-of-bounds offsets, and chains exceeding `MAX_POINTER_JUMPS = 16`.
- Input limits: message `<= 65535` bytes, domain labels `<= 63`, wire names `<= 255`, section records `<= 1024`, TXT chunks `<= 256`, email-auth records `<= 4096`, SPF include recursion clamped to `<= 16`.
- Highest-priority reports: parser loops, out-of-bounds reads, HashDoS regressions (must remain `std.SecureMap`), or RFC 8259 JSON escaping bugs.
