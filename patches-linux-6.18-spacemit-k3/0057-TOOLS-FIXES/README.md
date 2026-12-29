# TOOLS-FIXES (Linux 6.18, SpacemiT K3)

Build fixes for newer toolchains.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-libbpf-fix-discarded-qualifiers.patch](0001-libbpf-fix-discarded-qualifiers.patch) | libbpf: fix discarded qualifiers | 2 | 1 kB |
| [0002-perf-do-not-discard-const-qualifiers.patch](0002-perf-do-not-discard-const-qualifiers.patch) | perf: do not discard const qualifiers | 7 | 15 kB |

## Notes

- Only what v6.18.71 does not have yet is left here.
- `originals-commits/` keeps the previous single patch of this subject, made for v6.18.3, with the list of the
  original SpacemiT commits. It is not in `series`.
