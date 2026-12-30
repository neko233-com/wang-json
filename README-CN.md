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

## 精确有界 JSON DOM 0.2

ParseLimited 复用内置 JsonWire 唯一键扫描与严格字符串/整数解码，将已验证 token 投影到原有共享 JValue 树；完整合法 Unicode（代理对、控制字符转义）、精确 int64 极值。拒绝非法 JSON/UTF-8、转义后重复键、溢出、浮点/指数（整数 DOM 子集）、错误转义及超限，不返回部分树。默认1MiB UTF-8/64容器层/65536 token/4096对象键，显式上限8MiB/64/262144/4096。StringifyLimited 返回 Written.Ok/Text/Error，复用内置引用转义，无部分输出；默认1MiB/64/65536值/4096键，上限同上。Stringify 失败返回非合法 JSON 的空字符串。循环图达到深度限制时拒绝，普通共享所有权不改变；原有对象成员共享、插入顺序、JSON Pointer 空值区分保留。0.2.0 更正旧重复覆盖/数据损失；发行包身份不变，旧标签不变。实际 CWANG=0 严格19f26890 root/test/smoke、10/10 VM及smoke，无新增原生或全部 JSON 规范证明。
