# App source — upstream pin + SM-X115 patch

The app variant is a fork of `woshigenm/CVE-2026-98260`. Upstream is kept
pristine here and the SM-X115 changes are a patch.

## Layout

```
upstream/        woshigenm/CVE-2026-98260 at 0ffb8ff, unmodified
patches/0001-sm-x115.patch
../payloads/     final run-time binaries (ksud, ko-syms table), shared at repo root
```

## Upstream pin

| | |
| --- | --- |
| Repo | <https://github.com/woshigenm/CVE-2026-98260> |
| Commit | `0ffb8ffa0821fddbc978e9b8223220de72ce7e91` |
| Subject | Revert "chore: point the runtime files at the app work dir" |

## What the patch changes

`0001-sm-x115.patch` (514 lines) touches four files:

- `src/kernel_profile.h` — adds the
  `6.12.58-android16-6-abX115XXUBDZJ2-4k` profile (timer/task call sites,
  `cred_low21`, `selinux_state`, `init_*` symbols, `defex_fast_hash`).
- `app/native/cve98260.c` — SM-X115 handling.
- `app/src/com/rootcve/cve98260/MainActivity.java` — runtime wiring.
- `app/assets/run.sh` — runtime scripts.

The gta9 `ko-syms` table and the matching `ksud` binary are needed at run time
but are not tracked upstream; they live in [`../payloads/`](../payloads/).

Build and pulled artifacts (the APK, `kernelsu.ko`, `app/prebuilt/`,
`magicroot`) are ignored by the upstream `.gitignore` and are not carried here;
they are produced by the app's build scripts or supplied from the device
environment.

## Reproduce the working tree

```sh
git clone https://github.com/woshigenm/CVE-2026-98260.git
cd CVE-2026-98260
git checkout 0ffb8ffa0821fddbc978e9b8223220de72ce7e91
git apply /path/to/patches/0001-sm-x115.patch
cp ../payloads/ksud ../payloads/ko-syms-*.txt app/assets/
```

The patch was verified with `git apply --check` against the pinned commit.
