---
name: wang-json
description: "Use the published Wang JSON tree and RFC 6901 pointer subset with explicit shared-member and parsing boundaries."
---

<!-- wang-library-agent-skill:v1 -->
# wang-json

- Package `wang-json`, manifest version `0.1.1`, entry `src/lib.wang`.
- Source revision: `cf8876de050d44fee31eb839b65beb83d1398fbc` (published source reviewed remotely; not a current compiler/runtime acceptance result).
- No declared Git dependencies. Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer.
- For an existing compatible consumer, use the upstream named reference and retain its exact lock, e.g. `wjson = { git = "https://github.com/neko233-com/wang-json", branch = "main" }` under `[dependencies]`, then `import wjson;`. Do not silently update a lock or assume the old source compiles with a newer compiler.

## Choose the API

- `Parse` / `Stringify`: inspect `Doc.Ok` and `Doc.Error` before using `Root`.
- `NewObject`, `NewArray`, `Set`, `Push`, `Get`, `At`, `Keys`, `Len`: the reviewed published implementation shares object/array members across insertion and lookup; replacement keeps key position. Do not assume nested results are detached snapshots.
- `Pointer` / `HasPointer`: choose the presence predicate to distinguish JSON null from a missing pointer. Malformed escapes and array indices (including leading zeroes) are rejected.

## Boundaries and validation

- This is the documented integer-number JSON subset; floats/exponents are unsupported and the current Unicode handling is limited. Do not treat the codec as a comprehensive hostile-input/security parser, full JSON Schema validator or universal JSON implementation.
- The published source still contains legacy declaration syntax. Before claiming canonical compiler compatibility, check and migrate actual committed source deliberately; do not disable ownership or assume uncommitted changes are released.
- Affected committed test group: `tests/Json.test.wang`, including shared members/order, pointer and malformed-document vectors. From repo root: `wang check .`, `wang test tests/Json.test.wang --strict -j 1`, `wang test tests/Json.test.wang --strict --native -j 1`. These are intended commands, not newly executed verification receipts. Keep samples small and synthetic.
