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
