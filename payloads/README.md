# Payloads

Final built artifacts for SM-X115. Everything here is a binary or generated
table, kept out of the source trees so the code stays clean.

| File | What it is | SHA-256 |
| --- | --- | --- |
| `timer` | standalone CVE-2026-98260 exploit (`src/timer/timer.c`) | `b338f14f…2234eb` |
| `ksud` | KernelSU userspace loader (3.3.1) used by the app | `049491e2…3bfb1b` |
| `ko-syms-6.12.58-android16-6-abX115XXUBDZJ2-4k.txt` | symbol table for patching the KernelSU module on this release | `a9b20b82…4ddd82` |
| `kernelsu.ko` | KernelSU module, rebuilt from `ksu/` (reproduced exactly) | `74b371f4…da35dd` |

`SHA256SUMS` has the full hashes.

## Provenance

- `timer` is built from [`../src/timer/timer.c`](../src/timer/timer.c) and the
  `6.12.58-android16-6-abX115XXUBDZJ2-4k` profile. Build command in
  [`../README.md`](../README.md).
- `ksud` and the `ko-syms` table are the KernelSU pieces the app ships at run
  time; the KernelSU source and patch are under [`../ksu/`](../ksu/).

No device logs or firmware images belong here.
