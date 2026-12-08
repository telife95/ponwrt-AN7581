# AN7581-sonic-fullcone Enhanced Firmware (Linux 6.18 + SONiC Full Cone NAT)

[简体中文](README.md) | English

[![GitHub Actions Build Status](https://img.shields.io/github/actions/workflow/status/telife95/ponwrt-AN7581/build-zn504.yml?branch=sonic-fullcone&style=flat-square&logo=github)](https://github.com/telife95/ponwrt-AN7581/actions)
[![Latest Release](https://img.shields.io/github/v/release/telife95/ponwrt-AN7581?style=flat-square&logo=github)](https://github.com/telife95/ponwrt-AN7581/releases)
[![Target](https://img.shields.io/badge/SoC-Airoha%20AN7581-blue?style=flat-square)](https://github.com/telife95/ponwrt-AN7581)
[![Kernel](https://img.shields.io/badge/Kernel-Linux%206.18-informational?style=flat-square)](https://github.com/telife95/ponwrt-AN7581)
[![License](https://img.shields.io/badge/License-GPL--2.0-orange?style=flat-square)](LICENSE)

> [!IMPORTANT]
> **Scope & Testing Notice**
> This repository is an enhanced downstream build of [pbs05/ponwrt](https://github.com/pbs05/ponwrt) (ImmortalWrt / Linux `6.18`), with the **SONiC-style Full Cone NAT** from [mufeng05/openwrt-sonic-fullcone](https://github.com/mufeng05/openwrt-sonic-fullcone) fully integrated into the cloud build pipeline per that project's README. **All tuning and runtime verification are primarily based on FiberHome HG5585F-CT; the other 11 AN7581 PON models are built in the same multi-profile batch without hardware testing.**
> Back up stock partitions, Wi-Fi EEPROM calibration, and PON/PPPoE credentials before flashing.

The sections below highlight only the supported models and differences from upstream `pbs05/ponwrt`.

---

## 1. Supported AN7581 Models

Each CI run builds **12 AN7581 PON device profiles** (`CONFIG_TARGET_MULTI_PROFILE=y` with per-device rootfs), publishing `-squashfs-sysupgrade.itb`, `-initramfs-recovery.itb`, per-file `.sha256`, `ponwrt-airoha-an7581.manifest`, and `sha256sums.txt`:

| Vendor | Model | Image Profile Prefix | Hardware Summary | Test Status |
| :--- | :--- | :--- | :--- | :--- |
| **FiberHome** | **HG5585F-CT** | `ponwrt-airoha-an7581-fiberhome_hg5585f-ct` | AN7581 + MT7916D Wi-Fi 6 + 2.5G + USB | **Primary build & test target** |
| **FiberHome** | HG5585F-CU | `ponwrt-airoha-an7581-fiberhome_hg5585f-cu` | AN7581 + MT7916D Wi-Fi 6 + USB | Batch-built, untested on device |
| **FiberHome** | HG5382A | `ponwrt-airoha-an7581-fiberhome_hg5382a` | AN7581 + 2.5G wired ONT | Batch-built, untested on device |
| **FiberHome** | AN4475-G2 | `ponwrt-airoha-an7581-fiberhome_an4475-g2` | AN7581 + 10G xPON / FTTR platform (MT7990 Wi-Fi 7 kmod not bundled by default) | Batch-built, untested on device |
| **ZNXT** | ZN504XG-D | `ponwrt-airoha-an7581-znxt_zn504xg-d` | AN7581 + EN8811H 2.5G wired ONT | Batch-built (primary validation moved to HG5585F-CT) |
| **ZNXT** | ZN515XG-D | `ponwrt-airoha-an7581-znxt_zn515xg-d` | AN7581 + MT7916D Wi-Fi 6 + 2.5G + USB | Batch-built, untested on device |
| **H3C** | HM2004-DU | `ponwrt-airoha-an7581-h3c_hm2004-du` | AN7581 + MT7916D Wi-Fi 6 + 2.5G + USB | Batch-built, untested on device |
| **Gemtek** | XG2010G | `ponwrt-airoha-an7581-gemtek_xg2010g` | AN7581 + 2.5G / 10G wired ONT | Batch-built, untested on device |
| **Nokia** | XG-040G-MD (UBI) | `ponwrt-airoha-an7581-nokia_xg-040g-md-ubi` | AN7581 + 2.5G + USB ONT | Batch-built, untested on device |
| **Nokia** | XG-040G-MD (UBI-USB-SFP) | `ponwrt-airoha-an7581-nokia_xg-040g-md-ubi-usb-sfp` | AN7581 + USB-SFP variant | Batch-built, untested on device |
| **Nokia** | XG-040G-TF (UBI) | `ponwrt-airoha-an7581-nokia_xg-040g-tf-ubi` | AN7581 wired ONT | Batch-built, untested on device |
| **Unionman** | UNG00A | `ponwrt-airoha-an7581-unionman_ung00a` | AN7581 + 2.5G wired ONT | Batch-built, untested on device |

---

## 2. Key Differences vs. Upstream `pbs05/ponwrt`

1. **Wi-Fi 6 Hardware Offload (WED v1 TX + 98K NPU RX) & L1/L2 SER Recovery (MT7916 / HG5585F)**:
   - Kernel patches `990–997` + `948` and `mt76` patches `130–137` enable WED1 TX (`wed_enable=Y`, `wed_red_enable=Y`) and 98K NPU dual-core fast pipeline RX (`npu_enable=Y`, `npu_fast_flag=Y`) with cacheable `GFP_DMA32` RX pages; runtime-tunable via `/etc/modules.d/mt7915e`.
   - `948` enables PSE Port 7 shared buffer pool; `patch_tdma_lock.py` adds `lock_id=10` hardware mutex, `pkt_idx`/`len` bounds checks, and `fence iorw, iorw` to the 98K NPU firmware.
   - `997` + `137` fix L1 SER IRQ/WDMA `PRERES`/`WED_TX` ring-base preservation, prevent `retired=true` permanent NPU shutdown, fix L2 `wfsys_reset()` PCIe `CmpltTO`, and restore `MT_WFDMA_HOST_CONFIG_WED` + `MT_WFDMA_WED_RING_CONTROL` after L2 reset.
   - Board-allowlisted `10-mt7916-an-eeprom` (`START=08`), conflict-free 4-core IRQ pinning, and selective `phy1-ap0` RPS (`rps_cpus=3`).
2. **XG-PON / OLT Reliability & Config Preservation**:
   - `patches/05` adds `xgpon_rx_overrun_recovery` auto-healing (`restart_mac` with 60s cooldown) for steady-state `O5` `RX MBI FIFO overrun` (upstream `openwrt-pon-drivers` Issue #17).
   - `patches/01` & `02` provide EN7572 cold-start laser debounce, Web-selectable LOID padding, and OMCI wire-bytes inspection; `backup-fiberhome-pon.sh` / `restore-fiberhome-pon.sh` auto-protect `/etc/config/pon`, Honk, and Tailscale across upgrades via `/etc/sysupgrade.conf`.
3. **SONiC Full Cone NAT (core addition of this fork)**:
   - Integrated per the [openwrt-sonic-fullcone](https://github.com/mufeng05/openwrt-sonic-fullcone) README, fully replacing the former BCM fullcone stack (kernel patches are mutually exclusive).
   - Kernel: BCM fullcone (`982`/`983`/`985` + coolsnowwolf `984`) and the standalone `kmod-nft-fullcone` module are replaced by the official SONiC patches `984-987` (mapping lives in conntrack's own `nat_by_manip_src` hash table, bucket-locked, TCP+UDP, no extra .ko).
   - firewall4: the ImmortalWrt fullcone patch (global switch only) is removed; the CI script drops in the upstream sonic `001-sonic-fullcone.patch` (per-zone + per-proto control, always tracking upstream); ponwrt's Honk PPE gating, TUN exclusion, and bridge-flowtable Wi-Fi offload patches are rebased on top (`003`/`004`/`005`, against the post-sonic fw4.uc).
   - Userspace: iptables gains the `FULLCONE` target (`901`), firewall3 `fullconenat.patch` is replaced by the sonic patch, and LuCI gets per-zone fullcone options in the native firewall page (applied in CI by `scripts/add_sonic_fullcone.sh` after feeds, incl. zh_Hans translations).
   - Defaults preserved: `defaults.fullcone='0'` (same as before, keeping PPE hardware forwarding stable). Enable on demand:

     ```bash
     uci set firewall.@defaults[0].fullcone='1'
     uci set firewall.@zone[1].fullcone='1'
     uci add_list firewall.@zone[1].fullcone_proto='udp'   # optional: UDP only
     uci commit firewall && /etc/init.d/firewall restart
     nft list ruleset | grep fullcone
     ```

4. **Dual-Stack PPE Flow Offload, Networking & eBPF Proxy**:
   - Kernel `931`/`932`/`991`/`996` fix AN7581 IPv4+IPv6 PPPoE and bridge slave PPE hardware offload (`flow_offloading=1`, `flow_offloading_hw=1`, `fullcone=0`, `packet_steering=0`).
   - Drops `kmod-crypto-hw-eip93` to avoid DMA overhead/priority inversion, freeing 4x Cortex-A53 NEON; integrates `honk` eBPF (`DEBUG_INFO_BTF`, `KPROBES`, `/usr/libexec/honk-ppe-gate.sh`), `tailscale`, `ddns-scripts-cloudflare`, `zram-swap` (`lzo-rle`), 16MB socket buffers, SSDP/WSD `NOTRACK`, LAN RA MTU 1492, local NTP redirect, and disabled `br-lan` IGMP snooping.
5. **IPTV Error 1302 Fix & `rtp2httpd`**:
   - `patches/03` disables multicast bridge-port MAC learning (`learning=0`) and pins upstream BNG MAC statically; ships pre-configured `br-iptv` (`pon0.45` + `pon0.50`) and `rtp2httpd` on port `4022`.
6. **LuCI Themes & Telemetry**:
   - Bundles MaoFan (`maofan-data`, `luci-theme-maofan`, `luci-app-maofan`) as default theme with `0755` `maofan-collector` auto-start fix, plus Vantage and Footstrap themes, `luci-app-airoha-npu`, `luci-app-hqos`, `luci-app-cpufreq`, `luci-app-diskman`, `luci-app-ttyd` (`lws 5.1` fix), HTTPS uHTTPd, `rpcd` async scan, and `patches/04` upgrade reconnect wait fix.
7. **CI/CD**:
   - `.github/workflows/build-zn504.yml` combines `.ccache`, `staging_dir/host*`, and `staging_dir/tool*` caching with cache-generation rollover and applies the SONiC fullcone patches before building. **Manual dispatch supports selecting a single device profile (default FiberHome HG5585F-CU, or `all` for every model)**; push-triggered builds keep producing all models in one batch.

---

## 3. Flashing & Building

### Keep-Settings Sysupgrade (Recommended, Never Pass `-n`)

```bash
scp -O <firmware-name>-squashfs-sysupgrade.itb root@192.168.1.1:/tmp/sysupgrade.itb
ssh root@192.168.1.1 "sysupgrade -T /tmp/sysupgrade.itb"
ssh root@192.168.1.1 "/sbin/sysupgrade /tmp/sysupgrade.itb"
```

### Build from Source (Ubuntu 22.04 / 24.04)

```bash
git clone -b sonic-fullcone https://github.com/telife95/ponwrt-AN7581.git AN7581-sonic-fullcone
cd AN7581-sonic-fullcone

./scripts/feeds update -a
./scripts/feeds install -a
bash ./scripts/customize.sh
bash ./scripts/add_sonic_fullcone.sh

./scripts/kconfig.pl + configs/an7581.config configs/release.config > .config
make defconfig
make download -j$(nproc)
make -j$(nproc) || make -j1 V=s
```

Images are generated in `bin/targets/airoha/an7581/`.

---

## 4. Acknowledgements

- **[pbs05/ponwrt](https://github.com/pbs05/ponwrt)** · **[mufeng05/openwrt-sonic-fullcone](https://github.com/mufeng05/openwrt-sonic-fullcone)** (SONiC fullcone NAT integration) · **[sonic-net/sonic-linux-kernel](https://github.com/sonic-net/sonic-linux-kernel)** (original SONiC kernel patch) · **[huladabang/luci-theme-maofan](https://github.com/huladabang/luci-theme-maofan)** · **[1018ji/build-ponwrt-daily](https://github.com/1018ji/build-ponwrt-daily)** · **[legna05](https://github.com/legna05)** · **[LeoooChen/PonWRT-TYFZA1](https://github.com/LeoooChen/PonWRT-TYFZA1)** · **[Kahen/PonWrt-CI-UBI](https://github.com/Kahen/PonWrt-CI-UBI)** · **[NNdroid](https://github.com/NNdroid)** · **[oenhu](https://github.com/oenhu)** · **[daeuniverse/honk](https://github.com/daeuniverse/honk)** · **[stackia/rtp2httpd](https://github.com/stackia/rtp2httpd)** · **[rchen14b/luci-app-airoha-npu](https://github.com/rchen14b/luci-app-airoha-npu)** · **[VizzleTF/luci-theme-footstrap](https://github.com/VizzleTF/luci-theme-footstrap)** · **[ImmortalWrt](https://github.com/immortalwrt/immortalwrt)** · **[OpenWrt](https://github.com/openwrt/openwrt)**
