# ImmortalWrt - MT798x

```
This repository is worked on ImmortalWrt with MTK OpenWrt Feeds patches imported.
```

## Branch `mt798x-25.12` (kingflag/immortalwrt)

> Provenance and purpose of the rebased branch.

This branch (`mt798x-25.12`) is a rebased copy of
[`chasey-dev/immortalwrt-mt798x-rebase`](https://github.com/chasey-dev/immortalwrt-mt798x-rebase)
branch `25.12` (commit `475b0929907b...`, 2026-12-23) on top of
[`immortalwrt/immortalwrt`](https://github.com/immortalwrt/immortalwrt)
branch `openwrt-25.12` (commit `8ad73ba681cad9344e94cd4ca2093d681fe28471`,
2026-12-23).

- **Source**: 337 chasey-only commits (314 non-merge; 23 merge commits from
  "Merge ImmortalWrt Source" / "Merge MTK OpenWrt Feeds" were linearised during
  the rebase) were replayed onto the official base, followed by a parity commit
  that keeps the tree identical to the source snapshot (1118 files changed,
  +261,997 / -6,625 lines).
- **Contents**: MediaTek MT798x vendor Wi-Fi stack imported from MTK OpenWrt
  Feeds (`package/mtk/drivers/{mt_wifi,warp,conninfra,wifi-profile}` and related
  applications, including proprietary firmware binaries), `defconfig/` profiles
  and MTK device/board patches and profiles (including Bananapi BPI-R3 Mini, Aigo
  AGS21, CLX S20P/S20L/S20M and other MT798x boards).
- **Purpose**: firmware source used by `kingflag/wrt_action` for 25.12 builds
  (`chasey-25.12` variant), so MT798x targets get MediaTek vendor Wi-Fi instead
  of upstream mt76.
- **Notes**: contains non-upstreamable MediaTek proprietary drivers/firmware; do
  not submit these changes to official ImmortalWrt. To update, rebase a newer
  chasey-dev `25.12` snapshot onto the then-current official `openwrt-25.12` and
  repeat the parity step.
- **Why a separate branch (not merged into `master`)**: this fork's `master`
  tracks `immortalwrt/immortalwrt` `master` (the `SNAPSHOT` development line),
  while this branch is based on the `openwrt-25.12` release branch. The two
  official branches diverged on 2025-12-11; since then `master` has ~7,345
  unique commits and `openwrt-25.12` ~1,414. Merging this vendor tree into
  `master` would therefore hit widespread conflicts, mix incompatible
  release/development trees, and break the 25.12 kernel/config expectations used
  by `wrt_action`. It would also pollute `master` with non-upstreamable
  MediaTek Wi-Fi drivers/firmware and make syncing upstream and maintaining the
  other device branches (`s20p-support-official`, `ags21-support`) harder.

## Commit Cutoff Revisions

### ImmortalWrt: [8ad73ba](https://github.com/immortalwrt/immortalwrt/commit/8ad73ba681cad9344e94cd4ca2093d681fe28471)

```
projectsmirrors: drop dead kernel mirror

Signed-off-by: Tianling Shen <cnsztl@immortalwrt.org>
(cherry picked from commit 6e4641e185d08dc48298c32157fbcb12aa831d08)
```

### MTK OpenWrt Feeds: [dc15e8a](https://github.com/mediatek/mtk-openwrt-feeds/commit/dc15e8aadeace4d739cade5d11907559b9bb1bcc)

```
[kernel-6.12][common][eth/ppe][Fix build warnings and errors for 32-bit and config compatibility]

[Description]
Fix build warnings and errors for 32-bit and config compatibility.
 - Fix build error without CONFIG_XFRM.
 - Fix 64-bit division by using div64_u64().
 - Fix printf format warning by casting addr to unsigned long long.
 - Guard usxgmii debugfs entry with CONFIG_PCS_MTK_USXGMII.

[Root Cause]
N/A

[Solution]
N/A

[How to Verify]
N/A

[Info to Customer]
N/A


Change-Id: I97a527f70bd320612c211206602e622fc6cf6fff
```

### l1parser: [081bb31](https://github.com/chasey-dev/l1parser/commit/081bb31211efc74594d25bfd1bb5811f3408a205)

```
feat(ucode): add get all device map support
```
## About External Devices HNAT
> [!WARNING]
> Current HNAT support for external devices is basic and lack of complete test for various types. Please use with caution.

> [!IMPORTANT]
> Please keep interface `rxppd` in your bridge device (e.g. `br-lan`) while using external device HNAT.

### Support Matrix:
|               |  Ext as WAN   | Ext as LAN                |
|   :----:      |   :----:      | :----:                    |
|  **Ethernet** |      ✔️       |   ❌                     |
| **AP/ApCli**  |      ✔️       |   ⚠️(**Untested**)       |

## Acknowledgements
HNAT support for external devices is adapted from [Padavanonly's repo](https://github.com/padavanonly/immortalwrt-mt798x-6.6). 