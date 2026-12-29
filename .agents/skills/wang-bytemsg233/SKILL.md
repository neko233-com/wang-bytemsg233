---
name: wang-bytemsg233
description: "Encode checked ByteMsg233 wire fields with full-width integer support."
---

<!-- wang-library-agent-skill:v1 -->
# wang-bytemsg233

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-bytemsg233`, manifest version `0.1.0`, entry `src/lib.wang`.
- Source revision: `e8300337384b2084eeb543f256b2cc095458d317` (reviewed source, not a release tag).
- Catalog source evidence: `v0.1.0` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `bytemsg233 = { git = "https://github.com/neko233-com/wang-bytemsg233", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import bytemsg233;`. Do not silently update an existing lock.

## Choose the API

`NewWriter`, `NewReader`, `WriteUnsignedVarint`, `ReadUnsignedVarint`, `WriteSint64`, `ReaderOk`

- Use unsigned APIs for full uint64, signed ZigZag for int64, and always inspect WriterOk/ReaderOk before trusting values.

## Boundaries

- Wire subset only; no general schema compiler or automatic protocol interoperability claim. Sticky invalid field errors.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/BoundedWire.test.wang`, `tests/ByteMsg.test.wang`.
- Example from repo root: `wang test tests/BoundedWire.test.wang --strict -j 1` and `wang test tests/BoundedWire.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
