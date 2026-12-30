# wang-json

[English](README.md) | 简体中文

纯 Wang 通用 JSON 解析、序列化、值树与 RFC 6901 JSON Pointer 库。定位为可复用依赖：其他二方库在 `wang.toml` 声明它即可复用，不再重复手写 JSON 处理。

## 能力

- `Parse` / `Stringify`，支持对象、数组、字符串转义、整数、布尔与 null
- 类型化 `JValue` 树：`Get`、`Set`、`At`、`Push`、`Keys`、`Len`、`HasKey`、`AsString`、`AsInt`、`AsBool`
- RFC 6901 `Pointer` / `HasPointer`，支持 `~0` / `~1` 反转义
- 非法文档通过 `Doc.Error` 显式拒绝

对象和数组在插入与读取后共享内容。覆盖已有键时，键的位置保持不变。非法指针转义或数组下标会让 `Pointer` 返回 null，`HasPointer` 返回 false。

## 依赖示例

```toml
[dependencies]
WangJson = { git = "https://github.com/neko233-com/wang-json", branch = "main" }
```

```wang
import WangJson;
```

## 测试

```bash
wang test tests/Json.test.wang
wang test --native tests/Json.test.wang
```

## Canonical source / 规范源码

The current main uses `WangJson` as the code-visible alias and `src/Lib.wang` as the exact entry. Keep the existing Git distribution identity and lock the reviewed commit. Historical tag v0.1.1 is unchanged and is not the canonical source receipt. Current CWANG=0 Mac primary development compiler b7c9c8a64b3e: strict source ownership clean, VM 7/7 and smoke actual, identical prior/current test-list JSON (SHA-256 2d40a6e6b4c2e9b4ee0bc28d45191134acba10b528b5c7d1246c12bf25e0d689). No native or production parser qualification claimed.
