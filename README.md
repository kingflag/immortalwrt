<img src="https://avatars.githubusercontent.com/u/53193414?s=200&v=4" alt="logo" width="200" height="200" align="right">

# Branch `mt798x-24.10` (kingflag/immortalwrt)

This branch is based on official
[`immortalwrt/immortalwrt`](https://github.com/immortalwrt/immortalwrt)
branch `openwrt-24.10` (commit `dddb32150f89291c0b68e58dfdf098bfee0691fa`,
2026-12-23), with the MediaTek MT798x vendor support imported from
[`padavanonly/immortalwrt-mt798x-mtwifi`](https://github.com/padavanonly/immortalwrt-mt798x-mtwifi)
branch `openwrt-24.10-6.6` (commit `c377f2a9263b499a6656a290481e19a9824629ea`).

## Source and purpose

- **Upstream base**: official ImmortalWrt `openwrt-24.10`
  (`dddb32150f89291c0b68e58dfdf098bfee0691fa`), Linux 6.6.163.
- **Imported source**: `padavanonly/immortalwrt-mt798x-mtwifi`,
  `openwrt-24.10-6.6` (`c377f2a9263b499a6656a290481e19a9824629ea`). This
  tree carries MediaTek's MT798x vendor Wi-Fi and Ethernet SDK changes that
  are not accepted by upstream OpenWrt/ImmortalWrt.
- **Purpose**: provide a complete MT798x 24.10 build tree in
  `kingflag/immortalwrt` — vendor Wi-Fi, board support, boot packages,
  default configs and the vendor Ethernet/HNAT data path — without adding
  extra external repositories to the build workflow.

## Included contents

- **Vendor Wi-Fi**: `package/mtk` drivers (`mt_wifi`, `warp`, `conninfra`,
  `wifi-profile`, `mtwifi-cfg`, `datconf`), `iwinfo` MTK extensions,
  legacy `wifi-scripts`/netifd integration, `wifi_utility` kernel support
  and PCIe Wi-Fi reset patches, plus the required
  `CONFIG_WIRELESS_EXT`/WEXT options. `kmod-mt_wifi` and `kmod-warp`
  depend on `kmod-mediatek_hnat`.
- **MT798x board support**: MediaTek `filogic` DTS/DTSI files,
  `image/filogic.mk` device profiles, `filogic`/`base-files` board
  detection, LED, network, Wi-Fi MAC and upgrade scripts, plus
  `defconfig/` MT7981/MT7986 default configurations.
- **Boot packages**: `package/boot/uboot-mediatek`,
  `package/boot/arm-trusted-firmware-mediatek` and
  `package/boot/uboot-envtools` board definitions/patches.
- **Kernel / Ethernet**: MediaTek vendor and SDK patch series
  (`target/linux/mediatek/patches-6.6`, 311 patches) including HNAT
  (`mtk_hnat`), `mtk_eth_soc` offload/PPE/WED/LRO/RSS support, generic
  backport/pending/hack patches for Linux 6.6 (617 patches; 928 kernel
  patches in total), and the required `files`/`files-6.6` overlays.
  `package/kernel/linux/modules/netdevices.mk` provides the
  `kmod-mediatek_hnat` package.
- **Other padavanonly sync changes**: `emortal/autocore`,
  `autoksmbd`/`autosamba` helper updates, `fancontrol` and
  `luci-app-fancontrol`, firewall4 fullcone/flow-offload patches,
  dnsmasq CVE patches, uhttpd/wireless-tools updates, the padavanonly
  PPPoE-GRO and BCM fullcone-NAT generic kernel patches, the refreshed
  igc VLAN backport, and the matching `dl/` source tarballs.

## Vendored changes and compatibility notes

- The vendor series was rebased/adapted onto the newer Linux 6.6.163 tree
  used by official `openwrt-24.10`. Board-conflicting vendor patches
  (`999-2605`, `999-2710`, `999-2711`, `999-2719`) were adjusted to the
  upstream kernel context; obsolete duplicate patches and overlays
  superseded by official 24.10 were dropped. Four padavanonly generic
  patches were not imported because they conflict with Linux 6.6.163:
  the PPP `IFF_NO_QUEUE` and genphy C45 helper backports are already
  present in 6.6.163, and the two old MIPS TLB reverts target a code
  layout replaced upstream. All 928 kernel patches were checked against
  Linux 6.6.163 with GNU patch.
- This branch is intentionally standalone and contains proprietary,
  non-upstreamable MediaTek drivers and firmware. Do not submit these
  changes to official ImmortalWrt; do not merge this branch into `master`.

# Project ImmortalWrt

ImmortalWrt is a fork of [OpenWrt](https://openwrt.org), with more packages ported, more devices supported, default optimized profiles and localization modifications for mainland China users.<br/>
Compared to upstream, we allow to use (non-upstreamable) modifications/hacks to provide better feature/performance/support.

Default login address: http://192.168.1.1 or http://immortalwrt.lan, username: __root__, password: _none_.

## Download
Built firmware images are available for many architectures and come with a package selection to be used as WiFi home router. To quickly find a factory image usable to migrate from a vendor stock firmware to ImmortalWrt, try the *Firmware Selector*.

- [ImmortalWrt Firmware Selector](https://firmware-selector.immortalwrt.org/)

If your device is supported, please follow the **Info** link to see install instructions or consult the support resources listed below.

## Development
To build your own firmware you need a GNU/Linux, BSD or macOS system (case sensitive filesystem required). Cygwin is unsupported because of the lack of a case sensitive file system.<br/>

  ### Requirements
  To build with this project, Debian 11 is preferred. And you need use the CPU based on AMD64 architecture, with at least 4GB RAM and 25 GB available disk space. Make sure the __Internet__ is accessible.

  The following tools are needed to compile ImmortalWrt, the package names vary between distributions.

  - Here is an example for Debian/Ubuntu users:<br/>
    - Method 1:
      <details>
        <summary>Setup dependencies via APT</summary>

        ```bash
        sudo apt update -y
        sudo apt full-upgrade -y
        sudo apt install -y ack antlr3 asciidoc autoconf automake autopoint binutils bison build-essential \
          bzip2 ccache clang cmake cpio curl device-tree-compiler ecj fastjar flex gawk gettext gcc-multilib \
          g++-multilib git gnutls-dev gperf haveged help2man intltool lib32gcc-s1 libc6-dev-i386 libelf-dev \
          libglib2.0-dev libgmp3-dev libltdl-dev libmpc-dev libmpfr-dev libncurses-dev libpython3-dev \
          libreadline-dev libssl-dev libtool libyaml-dev libz-dev lld llvm lrzsz mkisofs msmtp nano \
          ninja-build p7zip p7zip-full patch pkgconf python3 python3-pip python3-ply python3-docutils \
          python3-pyelftools qemu-utils re2c rsync scons squashfs-tools subversion swig texinfo uglifyjs \
          upx-ucl unzip vim wget xmlto xxd zlib1g-dev zstd
        ```
      </details>
    - Method 2:
      ```bash
      sudo bash -c 'bash <(curl -s https://build-scripts.immortalwrt.org/init_build_environment.sh)'
      ```

  Note:
  - Do everything as an unprivileged user, not root, without sudo.
  - Using CPUs based on other architectures should be fine to compile ImmortalWrt, but more hacks are needed - No warranty at all.
  - You must __not__ have spaces or non-ascii characters in PATH or in the work folders on the drive.
  - If you're using Windows Subsystem for Linux (or WSL), removing Windows folders from PATH is required, please see [Build system setup WSL](https://openwrt.org/docs/guide-developer/build-system/wsl) documentation.
  - Using macOS as the host build OS is __not__ recommended. No warranty at all. You can get tips from [Build system setup macOS](https://openwrt.org/docs/guide-developer/build-system/buildroot.exigence.macosx) documentation.
  - For more details, please see [Build system setup](https://openwrt.org/docs/guide-developer/build-system/install-buildsystem) documentation.

  ### Quickstart
  1. Run `git clone -b <branch> --single-branch --filter=blob:none https://github.com/immortalwrt/immortalwrt` to clone the source code.
  2. Run `cd immortalwrt` to enter source directory.
  3. Run `./scripts/feeds update -a` to obtain all the latest package definitions defined in feeds.conf / feeds.conf.default
  4. Run `./scripts/feeds install -a` to install symlinks for all obtained packages into package/feeds/
  5. Run `make menuconfig` to select your preferred configuration for the toolchain, target system & firmware packages.
  6. Run `make` to build your firmware. This will download all sources, build the cross-compile toolchain and then cross-compile the GNU/Linux kernel & all chosen applications for your target system.

  ### Related Repositories
  The main repository uses multiple sub-repositories to manage packages of different categories. All packages are installed via the OpenWrt package manager called opkg. If you're looking to develop the web interface or port packages to ImmortalWrt, please find the fitting repository below.
  - [LuCI Web Interface](https://github.com/immortalwrt/luci): Modern and modular interface to control the device via a web browser.
  - [ImmortalWrt Packages](https://github.com/immortalwrt/packages): Community repository of ported packages.
  - [OpenWrt Routing](https://github.com/openwrt/routing): Packages specifically focused on (mesh) routing.
  - [OpenWrt Video](https://github.com/openwrt/video): Packages specifically focused on display servers and clients (Xorg and Wayland).

## Support Information
For a list of supported devices see the [OpenWrt Hardware Database](https://openwrt.org/supported_devices)
  ### Documentation
  - [Quick Start Guide](https://openwrt.org/docs/guide-quick-start/start)
  - [User Guide](https://openwrt.org/docs/guide-user/start)
  - [Developer Documentation](https://openwrt.org/docs/guide-developer/start)
  - [Technical Reference](https://openwrt.org/docs/techref/start)

  ### Support Community
  - Support Chat: group [@ctcgfw_openwrt_discuss](https://t.me/ctcgfw_openwrt_discuss) on [Telegram](https://telegram.org/).
  - Support Chat: group [#immortalwrt](https://matrix.to/#/#immortalwrt:matrix.org) on [Matrix](https://matrix.org/).

## License
ImmortalWrt is licensed under [GPL-2.0-only](https://spdx.org/licenses/GPL-2.0-only.html).

## Acknowledgements
<table>
  <tr>
    <td><a href="https://dlercloud.com/"><img src="https://user-images.githubusercontent.com/22235437/111103249-f9ec6e00-8588-11eb-9bfc-67cc55574555.png" width="183" height="52" border="0" alt="Dler Cloud"></a></td>
    <td><a href="https://www.jetbrains.com/"><img src="https://resources.jetbrains.com/storage/products/company/brand/logos/jb_square.png" width="120" height="120" border="0" alt="JetBrains Black Box Logo logo"></a></td>
    <td><a href="https://sourceforge.net/"><img src="https://sourceforge.net/sflogo.php?type=17&group_id=3663829" alt="SourceForge" width=200></a></td>
  </tr>
</table>
