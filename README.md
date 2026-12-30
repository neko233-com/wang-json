# wang-json

English | [简体中文](README-CN.md)

Generic pure Wang JSON parser, serializer, value tree and RFC 6901 JSON Pointer. Designed as a reusable dependency: other second-party Wang libraries declare it in `wang.toml` and import it instead of duplicating JSON handling.

## Features

- `Parse` / `Stringify` with object, array, string escapes, integer numbers, booleans and null
- Typed `JValue` tree with `Get`, `Set`, `At`, `Push`, `Keys`, `Len`, `HasKey`, `AsString`, `AsInt`, `AsBool`
- RFC 6901 `Pointer` / `HasPointer` including `~0` / `~1` unescaping
- Rejects malformed documents with explicit `Doc.Error`

Objects and arrays share their contents across insertion and lookup. Replacing a key preserves its position. Invalid pointer escapes and array indices return null and fail `HasPointer`.

## Dependency example

```toml
[dependencies]
WangJson = { git = "https://github.com/neko233-com/wang-json", branch = "main" }
```

```wang
import WangJson;
```

## Test

```bash
wang test tests/Json.test.wang
wang test --native tests/Json.test.wang
```

## Canonical source / 规范源码

The current main uses `WangJson` as the code-visible alias and `src/Lib.wang` as the exact entry. Keep the existing Git distribution identity and lock the reviewed commit. Historical tag v0.1.1 is unchanged and is not the canonical source receipt. Current CWANG=0 Mac primary development compiler b7c9c8a64b3e: strict source ownership clean, VM 7/7 and smoke actual, identical prior/current test-list JSON (SHA-256 2d40a6e6b4c2e9b4ee0bc28d45191134acba10b528b5c7d1246c12bf25e0d689). No native or production parser qualification claimed.

## Exact bounded JSON DOM 0.2

ParseLimited(text,maxBytes,maxDepth,maxTokens,maxObjectKeys) uses compiler JsonWire unique-key scanner, then checked exact string/integer token decoding into the existing shared JValue tree. Full escaped Unicode (including valid surrogate pairs and control escapes), exact signed int64 extrema. Reject invalid JSON/UTF-8, duplicate decoded keys, integer overflow, floats/exponents (documented integer-only DOM), malformed escapes, limits; no partial tree. Defaults 1MiB UTF-8, 64 container depth, 65536 tokens, 4096 keys/object; explicit ceilings 8MiB, 64, 262144, 4096. StringifyLimited(value,maxBytes,maxDepth,maxValues,maxObjectKeys) returns Written.Ok/Text/Error with compiler JsonWire quoting, exact shared tree traversal and no partial output; default 1MiB/64/65536 values/4096 keys, same ceilings. Stringify returns empty on failure (not valid JSON). Traversal of cyclic graphs refuses at configured depth; ordinary shared ownership/cycle policy unchanged. Existing root/member sharing, insertion order, Json Pointer null-vs-missing semantics unchanged. Version0.2.0 intentionally rejects duplicate-last-wins and data-losing old behavior; distribution identity and older tags unchanged. Actual strict19f2689062bb47d7bda30414ebe1b4c352696c47faf16c166d863b6e27d1cc55 CWANG=0 root/test/smoke, primary VM10/10 and smoke, no new native or all-JSON qualification.
