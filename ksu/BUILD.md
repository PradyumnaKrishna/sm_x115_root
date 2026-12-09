# KernelSU build source (v3.3.1 + SM-X115 patch)

The CVE-2026-98260 work on `SM-X115` targets KernelSU **3.3.1**
(`ksud 3.3.1-24-g528bafc5`, uapi 6). This directory keeps the upstream source
pristine and the device changes as a reviewable patch.

## Layout

```
upstream/                 KernelSU v3.3.1, unmodified
patches/0001-sm-x115-samsung-defex.patch
target.symvers           device kernel symbol CRCs (for MODVERSIONS)
K3-config.diff           device kernel config vs the prepared build tree
```

## Upstream pin

| | |
| --- | --- |
| Repo | <https://github.com/tiann/KernelSU> |
| Tag | `v3.3.1` |
| Commit | `0c0fdb960178fa12d80d6cbcfdcb6ad8be6a865d` |

## What the patch adds

`0001-sm-x115-samsung-defex.patch` is the exact delta between upstream v3.3.1
and the tree used on the device: 13 files, +430/−22. It adds the Samsung
integration under `kernel/compat/` (`samsung_defex.c`, `samsung_kdp.c`,
`ksu_samsung_kdp.h`) and wires it into `Kbuild`, `core/init.c`,
`hook/arm64/*`, `hook/tp_marker.c`, `policy/app_profile.c`, `feature/sucompat.c`
and `userspace/ksud/src/cli.rs`.

KDP code is compiled but inert on this device: `CONFIG_UH` is unset and there
are no `kdp_*`/`rkp_*` symbols. Only DEFEX is active.

## Applying

```sh
git clone --branch v3.3.1 https://github.com/tiann/KernelSU.git
cd KernelSU
git apply /path/to/patches/0001-sm-x115-samsung-defex.patch
```

The patch was verified with `git apply --check` against a fresh v3.3.1
checkout.

## Build environment

The module was built against a prepared tree from the Samsung 6.12 source
(`work/kernel-src/base/kernel-6.12`, Makefile 6.12.23) configured with the
device's exact `kernel.config`, then `olddefconfig` + `modules_prepare` for
`ARCH=arm64 LLVM=1 LLVM_IAS=1`.

- Compiler: Android clang **r536225** (19.0.1), LLD 19.0.1. It must be first on
  `PATH` so the recorded command is `clang`; the container's own `clang`
  (Debian 19.1.7) produces a different binary.
- Exact release string:
  `6.12.58-android16-6-abX115XXUBDZJ2-4k`.
- `MODVERSIONS=y`; CRCs come from `target.symvers`.
- SELinux headers generated with the tree's own `genheaders`.

### Verified build command

Run in a Linux build container with the prepared kernel tree mounted at the
same absolute paths the original used:

```sh
export PATH=/path/to/clang-r536225/bin:$PATH
make -C <kernel-src> O=<kernel-out> \
  M=<ksu>/kernel src=<ksu>/kernel \
  ARCH=arm64 LLVM=1 LLVM_IAS=1 CC=clang \
  CROSS_COMPILE=aarch64-linux-gnu- CLANG_TRIPLE=aarch64-linux-gnu- \
  CONFIG_KSU=m CONFIG_KSU_SAMSUNG_DEFEX=y KSU_VERSION=32680 \
  KBUILD_MODPOST_WARN=1 modules -j4
```

`KSU_VERSION` is normally `30000 + git rev-list --count`; without a `.git`
directory it must be passed explicitly (the v3.3.1 build is `32680`).
`KBUILD_MODPOST_WARN=1` is required because the module is built without the
kernel's `Module.symvers` (the app patches the 226 affected symbols at runtime).

The result was verified byte-for-byte:
`74b371f41d84616b7dcc1d00e31c1299a72420684be5ef3346e24f45e6da35dd`.

The device ABI audit passed 39 `sizeof` and 769 `offsetof` checks against the
device's `vmlinux.btf`. See the
[compatibility summary](../README.md#kernelsu-compatibility).

## Notes

- The kernel source and prepared output tree are **not** in this repository
  (multi-GB). `target.symvers` and `K3-config.diff` are the parts needed to
  reproduce the module ABI.
- The app's bundled module and `ksud` are under `../payloads/`.
