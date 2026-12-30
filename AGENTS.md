# wang-json agent guidance

- Load [the repository skill](.agents/skills/wang-json/SKILL.md) before using or changing this codec. Read the exact shared-member and pointer contracts from committed source.
- Use canonical PascalCase dependency keys, module/import aliases and file names; retain exact Git distribution identity. Preserve ownership rules during deliberate migration; never change shared-versus-detached behavior silently.
- Use targeted local checks and synthetic fixtures; preserve the shared dependency cache. Do not publish unpublished source, credentials or unrelated changes.
- Update the skill when APIs, failure semantics, dependencies or verification commands change.

<!-- wang-cwang-policy:v2 -->
## Native dependency policy

- Default validation and final acceptance for every official Wang library/feature, including optional TLS, H2, H3 and QUIC, require explicit `CWANG=0` with compiler-shipped verified target providers. No user-installed external archive, native library or C toolchain for official features. Prefer only affected VM/WBC or supported stock native tests.
- Never silently set `CWANG=1` or retry using a hosted toolchain after a stock failure. Unset transitional behavior or a link-only artifact is not proof of stock native execution. Report unsupported targets and actual gaps honestly.
- `CWANG=1` is restricted to an explicitly selected user-supplied foreign C ABI, dynamic library or external provider. Current official adapters that still need a separately supplied archive may have explicitly selected `CWANG=1` transitional compatibility receipts only; this is not final/default acceptance. Keep exact pins and do not broaden runtime/platform claims.
<!-- /wang-cwang-policy:v2 -->

Canonical WangJson import alias, exact distribution identity and reviewed locks. ParseLimited/StringifyLimited bounded checked JsonWire projection/quotation; no duplicate-key overwrite or lossy decoding. Preserve shared DOM semantics, integer-only numbers and top-level types. Never edit a dirty sibling checkout or claim full JSON conformance.
