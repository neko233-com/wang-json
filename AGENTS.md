# wang-json agent guidance

- Load [the repository skill](.agents/skills/wang-json/SKILL.md) before using or changing this codec. Read the exact shared-member and pointer contracts from committed source.
- Preserve canonical compiler and ownership rules during deliberate migration; never change shared-versus-detached behavior silently.
- Use targeted local checks and synthetic fixtures; preserve the shared dependency cache. Do not publish unpublished source, credentials or unrelated changes.
- Update the skill when APIs, failure semantics, dependencies or verification commands change.

<!-- wang-cwang-policy:v1 -->
## Native dependency policy

- Default validation is explicit `CWANG=0`. Prefer `CWANG=0 wang check .` and only the affected VM/WBC or supported stock native tests. Keep normal Wang packages free of unnecessary system toolchain/library dependencies.
- Never silently set `CWANG=1` or retry using a hosted toolchain after a stock failure. Unset transitional behavior or a link-only artifact is not proof of stock native execution. Report unsupported targets and actual gaps honestly.
- `CWANG=1` is restricted to an explicitly selected, separately documented external C/native-adapter build (such as a reviewed TLS archive or FFI); it is not the normal/default validation gate. Preserve exact dependency pins and do not broaden runtime/platform claims.
<!-- /wang-cwang-policy:v1 -->
