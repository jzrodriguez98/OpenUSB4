<h1 align="center">OpenUSB4</h1>

<p align="center"><b>Native macOS Thunderbolt 4 / USB4 driver for Intel integrated controllers</b><br>macOS 15 Sequoia &amp; 26 Tahoe · 40 Gb/s PCIe · Native Thunderbolt Bridge · S0ix · Intel 11th Gen to Core Ultra</p>

<p align="center"><a href="https://github.com/yuanshuai2017/OpenUSB4/releases/latest"><img src="https://img.shields.io/github/v/release/yuanshuai2017/OpenUSB4?label=release"></a> <img src="https://img.shields.io/badge/macOS-15%20%26%2026-blue"> <img src="https://img.shields.io/badge/arch-x86__64-lightgrey"> <img src="https://img.shields.io/badge/license-BSD--3--Clause-green"></p>

<p align="center"><a href="README_CN.md">简体中文</a></p>

If it works for you, a ⭐ on [GitHub](https://github.com/yuanshuai2017/OpenUSB4) helps other Intel users find it.

---

OpenUSB4 is a native macOS Software Connection Manager (SW CM) and Firmware ICM kernel driver for Intel integrated Thunderbolt 4 / USB4 controllers. No DSDT or `SSDT-XOSI` edits are required — it negotiates ACPI `_PS0`/`_OSC`, establishes 40 Gb/s dual-lane PCIe tunnels, publishes native System Information topology, and registers macOS's built-in Thunderbolt Bridge (`bridge0`).

## What works

| Feature | Scope | Status |
| --- | --- | --- |
| 40 Gb/s Dual-Lane Bonding & PCIe tunneling (NVMe, docks, etc.) | SW CM (12th Gen – Core Ultra) | ✅ Works |
| Hot-plug, dual-port swap & cold-boot / reboot without replugging | SW CM | ✅ Works |
| Native **System Information → Thunderbolt/USB4** (`SPThunderboltDataType`) | SW CM & ICM | ✅ Works |
| Pure MSI event-driven mode & S0ix sleep / wake (`D3hot` + `TDM0._PS3` + TRP LTR reset) | Lunar Lake / SW CM | ✅ Works |
| Native **Thunderbolt Bridge (`bridge0`)** with 64 KB IPv4 TSO & `TBNET_E2E` | Tiger Lake ICM | ✅ Works |
| Native **Thunderbolt Bridge (`bridge0`)** via SW CM XDomain + DMA Hop | SW CM (12th Gen – Core Ultra) | 🧪 Experimental — single-host `bridge0` verified; dual-host link testing welcomed |
| USB4 internal DisplayPort tunneling (note: Type-C DP Alt Mode works independently) | All | ⏳ Not yet |
| Multi-hop daisy chains (`Depth >= 2`) | All | ⏳ Not yet |

**40 Gb/s link · 1802 MB/s NVMe read · 18.3 Gbps Thunderbolt Bridge · 99.7% S0ix `SLP_S0`**

Measured on an H3C MegaBook 14 (Lunar Lake Core Ultra 5 228V, macOS 26.7.3, `ASM2464PD` + 128 GB OEM SK hynix SSD, `S0ixStandby`) and Tiger Lake ICM (`9a1b`/`9a1d`, macOS 15.8.2) connected directly to an M4 Mac mini over `bridge0`.

<p align="center">
  <img width="820" alt="System Information Thunderbolt/USB4" src="https://github.com/user-attachments/assets/d7ca8cf9-f2ee-4108-bafa-255f9c9306ad" />
  <br>
  <img width="517" alt="PCIe NVMe 8.0 GT/s x4" src="https://github.com/user-attachments/assets/9d1fddd7-812f-4eca-bfff-21cde795149a" />
</p>

## Supported controllers

| Generation | NHI PCI IDs (`8086:xxxx`) | Paired TRP IDs | Status |
| --- | --- | --- | --- |
| **Lunar Lake-M** (Core Ultra 200V) | `a833`, `a834` | `a84e`, `a84f`, `a860`, `a837` | ✅ Verified (`a833`, macOS 26.7.3) |
| **Arrow Lake-S/H & Meteor Lake-P/H** | `7ec2`, `7ec3` | `7ec4`, `7ec5`, `7ec6`, `7ec7` | ✅ Verified (`7ec2`, Z890, macOS 15.8.1) |
| **Alder Lake** (12th Gen) | `463e`, `466d` | `466e`, `463f`, `462f`, `461f` | ✅ Verified (`463e`, i7-12700H, macOS 26.7.3) |
| **Tiger Lake** (11th Gen UP3/UP4/H) | `9a1b`, `9a1d`, `9a1f`, `9a21` | `9a23`–`9a29`, `9a2b`–`9a31` | ✅ Verified (`9a1b`/`9a1d` PR #4; `9a1f` Issue #5, ICM + `bridge0`) |
| **Meteor Lake-M** | `7eb2` | `7eb4`, `7eb5` | 🧪 Built-in (awaiting test) |
| **Raptor Lake** (13th/14th Gen) | `a73e`, `a76d` | `a76e`, `a73f`, `a72f`, `a71f` | 🧪 Built-in (awaiting test) |
| **Panther Lake-M/P** (Core Ultra Series 3) | `e333`, `e334`, `e433`, `e434` | `e34e`/`e34f`/`e360`/`e337`, `e44e`/`e44f`/`e460`/`e437` | 🧪 Built-in (awaiting test) |
| **Maple Ridge** (discrete JHL8540/JHL8340 PCIe card, firmware ICM) | `1137`, `1134` | none (tunnel bridges sit below the card's own switch) | 🧪 Built-in (awaiting test; discrete cards also need the Apple Thunderbolt NHI spoof removed, see below) |

Not supported yet: **10th Gen Ice Lake** (`8a17`/`8a0d`, excluded because Apple's native `IOThunderboltFamily.kext` already handles it) and the older discrete controllers (Alpine Ridge, Titan Ridge).

## Install

1. Download `OpenUSB4.kext` from [Releases](https://github.com/yuanshuai2017/OpenUSB4/releases) (or build from source).
2. Copy `OpenUSB4.kext` to `EFI/OC/Kexts/` and add it under `Kernel → Add` in `EFI/OC/config.plist` (replace `LNLUSB4.kext` if upgrading).
3. Do **not** install into `/Library/Extensions` or load via `kmutil load` / AuxKC.
4. Keep a backup EFI and verify Apple's `IOThunderboltFamily.kext` is not loaded (`kextstat | grep IOThunderbolt`) to avoid class-name conflicts with `TBReportNodes`.

### Boot arguments

| Argument | Effect |
| --- | --- |
| `-openusb4_off` | Completely skips loading OpenUSB4 (emergency kill switch; legacy `-lnlusb4_off` also works). |
| `-openusb4_nonet` | Disables the Thunderbolt Bridge (`bridge0`) virtual Ethernet device while keeping USB4 PCIe tunneling. |
| `-openusb4_noe2e` | Disables NHI hardware E2E flow control (`TBNET_E2E`) on the ThunderboltIP RX ring (enabled by default). |

### Discrete Maple Ridge add-in cards (experimental)

Maple Ridge (`8086:1137` 4C / `8086:1134` 2C, e.g. JHL8540 cards) runs the firmware ICM, so OpenUSB4 uses the same ICM path as Tiger Lake with the integrated-only parts turned off: no ForcePower / LTR (`VS_CAP_22/15/16`), no LC mailbox (`VS_CAP_18/19`), no `VS_CAP_10/11` UUID reads, no `_OSC` USB4 grant, no PHY port reset on boot (it would retrain links that already carry PCIe tunnels), and no SW CM fallback if the ICM handshake fails (the kext then stays passive and sets `Stage2_Init_Failure`).

- The card must enumerate with its real ID. Remove any SSDT that spoofs the NHI to `0x15EB` / class `0x088000` (that is what makes Apple's `IOThunderboltFamily` bind), otherwise OpenUSB4 never matches and Apple's family conflicts with `TBReportNodes`.
- Check `kextstat | grep IOThunderbolt` shows nothing from Apple, and that your PCIe hot-plug still works (the firmware builds the tunnels itself).
- Sleep/wake (sends `NHI_MAILBOX_DRV_UNLOADS`, then `ICM_DRIVER_READY` on wake) is untested on real hardware.
- Useful when reporting: `ioreg -l -w0 -r -c OpenUSB4`, `system_profiler SPThunderboltDataType`, `log show --last boot | grep OpenUSB4`. The host router DID printed by `ICM HOST ROUTER:` can be added to `hrSwitchDid` for a proper name.

## Known notes

- **Tiger Lake ICM first-link idle ping**: On 11th Gen Tiger Lake (ICM firmware), the first link after boot sees ~`5.5 ms` idle ping (0% loss; drops to ~`0.4 ms` under load / `18.3 Gbps`). Replugging the cable once brings idle ping down to ~`0.5 ms`. SW CM platforms (12th Gen+) are unaffected.
- **NullMoth NVIDIA driver compatibility**: When an NVIDIA dGPU shares the `PC00` root bridge with Thunderbolt, `IOPCIFamily` bridge reconfiguration on hot-plug/wake can trigger a NullMoth CE hang ([nullmoth/nvidia-macos-driver#769](https://github.com/nullmoth/nvidia-macos-driver/issues/769)).
- **ExpressCard menu bar icon**: macOS may show the native ExpressCard eject icon when a hot-pluggable PCIe NVMe is attached; hold `⌘` and drag it off the menu bar to hide it.

## Reporting a problem

Open a [GitHub Issue](https://github.com/yuanshuai2017/OpenUSB4/issues) with your CPU / motherboard, macOS version, connected device, and the output of:

```sh
ioreg -l -w0 -c OpenUSB4 | grep -E "Stage|Probe"
system_profiler SPThunderboltDataType
```

## Build

Requires Xcode Command Line Tools (macOS SDK with `Kernel.framework`). Default target is `MACOS_MIN=15.5` (works on macOS 15 Sequoia and macOS 26 Tahoe; override via `make MACOS_MIN=26.5`).

```sh
make clean && make
```

The built kext is placed at `build/OpenUSB4.kext`. To add a new Intel integrated controller, add its PCI ID to `Info.plist` (`IOPCIMatch`) and one row to `kUSB4PlatformTable` in [USB4Regs.hpp](USB4Regs.hpp).

## Credits

- [@qqaoshi888](https://github.com/qqaoshi888) — Tiger Lake firmware ICM support, ThunderboltIP networking ported from Linux, and dual-host `18.3 Gbps` `bridge0` verification (PR #4)
- [@daliansky](https://github.com/daliansky) — Arrow Lake-S (Z890) verification, `-fno-use-cxa-atexit` macOS 15 prelink fix, TX IRQ cleanup, and downstream HotPlug `NOTIFY_ACK` storm fix (PR #2)
- [@bmwisbmw](https://github.com/bmwisbmw) — 12th Gen Alder Lake (`8086:463e`) verification and NullMoth compatibility investigation (Issue #1)
- [@yimaochem](https://github.com/yimaochem) — Tiger Lake-H (`8086:9a1f`) ICM & native `bridge0` verification (Issue #5)
- Linux `drivers/thunderbolt` & `thunderbolt-net` — protocol and hardware register reference

## License

BSD 3-Clause. See [LICENSE](LICENSE).
