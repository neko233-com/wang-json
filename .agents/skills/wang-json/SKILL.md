---
name: wang-json
description: "Use the published Wang JSON tree and RFC 6901 pointer subset with explicit shared-member and parsing boundaries."
---

<!-- wang-library-agent-skill:v1 -->
# wang-json

- Package `wang-json`, manifest version `0.2.0`, entry `src/Lib.wang`.
- Source revision: `2251a7db0924db050484e8675f1cb55cd154744f` (actual canonical primary development source; not a release tag).
- No declared Git dependencies. Read `wang.toml`, `src/Lib.wang`, and `README.md` before implementing a consumer.
- For an existing compatible consumer, use the upstream named reference and retain its exact lock, e.g. `WangJson = { git = "https://github.com/neko233-com/wang-json", branch = "main" }` under `[dependencies]`, then `import WangJson;`. Do not silently update a lock or assume the old source compiles with a newer compiler.

## Choose the API

- `Parse` / `Stringify`: inspect `Doc.Ok` and `Doc.Error` before using `Root`.
- `NewObject`, `NewArray`, `Set`, `Push`, `Get`, `At`, `Keys`, `Len`: the reviewed published implementation shares object/array members across insertion and lookup; replacement keeps key position. Do not assume nested results are detached snapshots.
- `Pointer` / `HasPointer`: choose the presence predicate to distinguish JSON null from a missing pointer. Malformed escapes and array indices (including leading zeroes) are rejected.

## Boundaries and validation

- This is the documented integer-number JSON subset; floats/exponents are unsupported. Exact Unicode scalar and escaped control decoding via JsonWire; decoded duplicate keys and signed64 overflow are refused. Do not treat the codec as a comprehensive hostile-input/security parser, full JSON Schema validator or universal JSON implementation.
- Canonical migration checked with CWANG=0 Mac primary compiler b7c9c8a64b3e: strict ownership clean, 7/7 VM and original smoke actual; test discovery unchanged. No native/WBC qualification or unpublished source included.
- Affected committed test group: `tests/Json.test.wang`, including shared members/order, pointer and malformed-document vectors. From repo root: `wang check .`, `wang test tests/Json.test.wang --strict -j 1`, `wang test tests/Json.test.wang --strict --native -j 1`. These are intended commands, not newly executed verification receipts. Keep samples small and synthetic.

## Exact bounded JSON DOM 0.2

ParseLimited(text,maxBytes,maxDepth,maxTokens,maxObjectKeys) uses compiler JsonWire unique-key scanner, then checked exact string/integer token decoding into the existing shared JValue tree. Full escaped Unicode (including valid surrogate pairs and control escapes), exact signed int64 extrema. Reject invalid JSON/UTF-8, duplicate decoded keys, integer overflow, floats/exponents (documented integer-only DOM), malformed escapes, limits; no partial tree. Defaults 1MiB UTF-8, 64 container depth, 65536 tokens, 4096 keys/object; explicit ceilings 8MiB, 64, 262144, 4096. StringifyLimited(value,maxBytes,maxDepth,maxValues,maxObjectKeys) returns Written.Ok/Text/Error with compiler JsonWire quoting, exact shared tree traversal and no partial output; default 1MiB/64/65536 values/4096 keys, same ceilings. Stringify returns empty on failure (not valid JSON). Traversal of cyclic graphs refuses at configured depth; ordinary shared ownership/cycle policy unchanged. Existing root/member sharing, insertion order, Json Pointer null-vs-missing semantics unchanged. Version0.2.0 intentionally rejects duplicate-last-wins and data-losing old behavior; distribution identity and older tags unchanged. Actual strict19f2689062bb47d7bda30414ebe1b4c352696c47faf16c166d863b6e27d1cc55 CWANG=0 root/test/smoke, primary VM10/10 and smoke, no new native or all-JSON qualification.

Current source SHA256 04b1bead08f50703a92302542dff2363c1ba59686e87b83db1117010480a80da; previous source identities historical.
