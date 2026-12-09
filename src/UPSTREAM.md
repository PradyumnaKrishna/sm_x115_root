# Upstream

`src/` is adapted from the public CVE-2026-98260 exploit trees.

| | |
| --- | --- |
| Repo | <https://github.com/YuKongA/CVE-2026-98260> |
| Commit | `ddea8125eeda2dfaf374764ccaf7c45ddc441394` |
| Subject | Add 6.6.118-android15-8-gf72a02f47f4b-abogki551678766-4k (#4) |

Related lineage:

- `timer/timer.c` is adapted from `woshigenm/CVE-2026-98260`
  (`src/uid0.c`, `src/poc.c`), MIT.
- `tools/extract/` comes from `YuKongA/ghostlock-app` → `tools/extract_rs`,
  Apache-2.0 (`Copyright (c) 2026 YuKongA`, per the shipped NOTICE).

  Note: the same `extract_rs` sources also appear in
  `LSPosed/LSPrivilege` (`tools/extract_rs`), byte-identical apart from the
  header comment. That is recorded here as an observation only; the copyright
  attribution follows the NOTICE that shipped with the source this tree
  vendored.

The SM-X115 profile
([`timer/kbuilds/6.12.58-android16-6-abX115XXUBDZJ2-4k.h`](timer/kbuilds/6.12.58-android16-6-abX115XXUBDZJ2-4k.h))
and the extractor fix in `tools/extract/src/derive.rs` are local porting work.

To compare against upstream:

```sh
git clone https://github.com/YuKongA/CVE-2026-98260.git
cd CVE-2026-98260
git checkout ddea8125eeda2dfaf374764ccaf7c45ddc441394
diff -ru . /path/to/this/repo/src
```
