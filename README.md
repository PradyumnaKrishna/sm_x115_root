# CVE-2026-98260 on the Samsung Galaxy Tab A9

Research on a Linux kernel POSIX CPU timer use-after-free on the Samsung Galaxy
Tab A9 (SM-X115). On the tested firmware, I observed a UID 0 shell and a
successful KernelSU v3.3.1-based module load in a separate test. Both results
lasted for the current boot session. The tests involved no partition flashing
or bootloader unlock.

| Tested detail | Value |
| --- | --- |
| Model and firmware region | Samsung Galaxy Tab A9 (SM-X115), INS |
| Firmware | `X115XXUBDZJ2` |
| Android security patch level | `2026-07-05` |
| Kernel release | `6.12.58-android16-6-abX115XXUBDZJ2-4k` |

## How it works

During a failed process execution, the kernel can free a POSIX CPU timer while
its entry is still in a timer queue. Later cleanup can access that freed
memory. The upstream fix moves timer cleanup earlier so the queue is cleared
before the failure can occur. [CVE record](https://www.cve.org/CVERecord?id=CVE-2026-98260)

## Build

The payload is a static arm64 binary built from `src/timer/timer.c` with the
Android NDK (r29 here). `src/timer/kbuilds/` selects constants by exact
`uname -r`, and `src/timer/kbuilds/6.12.58-android16-6-abX115XXUBDZJ2-4k.h` is
the SM-X115 profile.

```sh
cd src/timer
NDK=/path/to/android-ndk-r29
CC=$NDK/toolchains/llvm/prebuilt/<host>/bin/aarch64-linux-android35-clang
$CC -O2 -std=gnu11 -static -fno-stack-protector -fno-pic -I. \
    -ffunction-sections -fdata-sections timer.c -o timer \
    -Wl,--gc-sections -Wl,-s -Wl,--build-id=none -Wl,-z,norelro -pthread
```

`<host>` is `darwin-x86_64` on this machine or `linux-x86_64` on Linux. The
checked-in `payloads/timer` was reproduced byte-for-byte (`b338f14f…`).

After cloning, fetch the pinned submodules with
`git submodule update --init` (or clone with `--recurse-submodules`).

The KernelSU module builds from `ksu/upstream` + `ksu/patches/`; the exact
verified command is in [`ksu/BUILD.md`](ksu/BUILD.md). The app builds from
`app/upstream` + `app/patches/`; see [`app/UPSTREAM.md`](app/UPSTREAM.md) and
`app/upstream/app/build_apk.sh`.

## Run

Prepare a directory on the tablet, then run the payload:

```sh
adb push payloads/timer /data/local/tmp/cve98260/timer
adb shell chmod 755 /data/local/tmp/cve98260/timer
adb shell 'cd /data/local/tmp/cve98260 && setsid ./timer >run.log 2>&1 </dev/null &'
adb shell cat /data/local/tmp/cve98260/run.log
```

`timer build`, `timer ids` and `timer leak` are non-triggering diagnostics;
`timer shell` opens an interactive UID 0 shell; `timer fake` uses the fake-cred
path to load KernelSU.

For the app, install the APK and start it with Shizuku running as shell:

```sh
adb install -r build/CVE98260Root.apk
```

Run one attempt per boot. A failed attempt parks processes holding zombies;
reboot to clean up and never `kill` them after the timer UAF has triggered.

## Results

Short version, for the tested firmware only:

- UID 0 shell reached in `u:r:shell:s0` on multiple attempts
  (`ROOT_SHELL_OK`); bounding-set capabilities only, no `CAP_DAC_OVERRIDE`.
- KernelSU v3.3.1-based module patched for the release
  (`PATCHED=226 MISSING=0`, matching vermagic) and loaded in a successful run
  (`KSU_CHAIN_OK`, `su` context `u:r:ksu:s0`).
- The load step is not reliable. A later run was killed by Samsung DEFEX when
  it exec'd the loader after the credential write (`credential violation`, exit
  `0x9`). There is no measured per-boot success rate.
- Runtime only: nothing was flashed, the bootloader stayed locked, and a reboot
  removes the result.

## Check your firmware

1. Open **Settings → About tablet → Software information**. Record the build
   number, Android security patch level, and kernel version. Find the model
   number on the **About tablet** page.
2. Compare those values with the tested configuration above. Only the listed
   SM-X115 firmware was tested.
3. Check Samsung's security bulletins and the available software updates for
   your model and region. Linux lists 6.12.112 as the first fixed upstream
   release in the 6.12 series. Samsung can backport that fix without changing
   to 6.12.112. The first fixed Samsung firmware remains unverified.
   [Samsung security bulletins](https://security.samsungmobile.com/securityUpdate.smsb)

## KernelSU compatibility

The KernelSU baseline is upstream `v3.3.1` at commit
`0c0fdb960178fa12d80d6cbcfdcb6ad8be6a865d`.
[Pinned KernelSU commit](https://github.com/tiann/KernelSU/commit/0c0fdb960178fa12d80d6cbcfdcb6ad8be6a865d)

On the tested firmware, the compatibility audit passed 39 structure-size
checks and 769 field-offset checks against type information from the device
kernel. The audit covered the kernel layouts used by this build.

## Reporting and license

Report newly discovered vulnerabilities through the relevant vendor's private
channel. [Linux kernel security reporting](https://docs.kernel.org/process/security-bugs.html)

The SM-X115 contributions are MIT-licensed. See the
[MIT license](LICENSE) and [third-party notices](NOTICE.md) for attribution and
component license details.
