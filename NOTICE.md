# Third-Party Notices

The root [MIT license](LICENSE) credits YuKongA, woshigenm, and PradyumnaKrishna
for their respective contributions. The component notices below identify
separately licensed material.

The Android app (`app/`) compiles against, and packages compiled classes from,
the Shizuku client libraries. They are build inputs and are not stored in this
repository; the exact files are identified by SHA-256 because the local jars do
not embed an upstream version string.

| Component | Version | Source | License | Redistributed in APK | Modified | Notes |
|---|---|---|---|---|---|---|
| `shizuku-api.jar` | local jar, version not embedded; SHA-256 `4315fcd853f487321548be5a997749fe43105fa29aaaa6f6e7a8cdc958a38357` | <https://github.com/RikkaApps/Shizuku> | Apache-2.0 | yes, compiled into `classes.dex` | no | Shizuku client API used by the app UI |
| `shizuku-aidl.jar` | local jar, version not embedded; SHA-256 `584945c98f21b0c4e3ccdb74b51528f89852174c30bb2a4786c43a8ca456e496` | <https://github.com/RikkaApps/Shizuku> | Apache-2.0 | yes, compiled into `classes.dex` | no | AIDL interfaces |
| `shizuku-shared.jar` | local jar, version not embedded; SHA-256 `8557b8c715d374f8da18e148ca5b971d1c7435e91447e6d4f7664403c7328760` | <https://github.com/RikkaApps/Shizuku> | Apache-2.0 | yes, compiled into `classes.dex` | no | shared constants and helpers |
| `shizuku-provider.jar` | local jar, version not embedded; SHA-256 `35aee86b938cb8d06b315c9d73c30f41ec7cfdc10009a5de83733bc5c4db5051` | <https://github.com/RikkaApps/Shizuku> | Apache-2.0 | yes, compiled into `classes.dex` | no | Shizuku provider client |

Shizuku is Copyright (c) RikkaApps and is distributed under the Apache
License, Version 2.0: <https://www.apache.org/licenses/LICENSE-2.0>.

The Android platform `android.jar` is used at build time only (as the
`-classpath`/`--lib` input); its classes are provided by the device at runtime
and are not packaged. No other third-party jars are compiled into the APK in
addition to this project's own classes and the four Shizuku jars listed above.
The Android SDK build tools are used at build time only and are not
redistributed.

## CVE-2026-98260 exploit lineage

- `src/timer/` is adapted from `YuKongA/CVE-2026-98260` and
  `woshigenm/CVE-2026-98260` (MIT), Copyright (c) 2026 YuKongA and
  woshigenm. See the [source notice](src/NOTICE) and [MIT license](src/LICENSE).
- `src/tools/extract/` incorporates material from
  `YuKongA/ghostlock-app/tools/extract_rs`. See the
  [extractor notice](src/tools/extract/NOTICE) and
  [Apache 2.0 license](src/tools/extract/LICENSE).
- The SM-X115 kernel profile, DEFEX bypass and device notes in this repository
  are the local porting work.

## KernelSU

- The vendored KernelSU source is based on v3.3.1. The upstream tree includes
  [GPL version 2 for the kernel module](ksu/source/upstream/kernel/LICENSE)
  and a [top-level GPL version 3 license](ksu/source/upstream/LICENSE).
