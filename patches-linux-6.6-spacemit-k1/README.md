# SpacemiT patches for Linux 6.6

These patches add the changes of the SpacemiT `k1-bl-v2.2.y` tree (`0faf1c69bee4`, submodule `linux-6.6-spacemit-k1`)
to the original Linux **v6.6.166** (`92d8838b168b`, submodule `linux-6.6`). They are organized by subject, one folder each,
and inside each folder as a logical series, similar to a kernel submission.

SpacemiT started from **v6.6.63**. The patches were ported from there to v6.6.166, so the result is the SpacemiT
work plus the stable fixes in between, not an exact copy of the SpacemiT tree. The set for v6.6.63, which
reproduces that tree exactly, is in commit `d546d78` of this repository.

## How to apply

From the root of this repository, create a branch in the `linux-6.6` submodule:

```bash
git -C linux-6.6 switch -c spacemit v6.6.166
```

```bash
while read -r p; do git -C linux-6.6 apply --index --whitespace=nowarn "$PWD/patches-linux-6.6-spacemit-k1/$p" || break; done < patches-linux-6.6-spacemit-k1/series
```

This stages the result without creating commits. The patches are plain diffs with a description and no mail
headers, so `git am` does not work.

## Notes

- Folders and patches are numbered in the order of application, which is also listed in `series`. Order matters:
  shared files such as Kconfig, Makefiles and device trees are split between subjects.
- Core subjects come first, then the base device trees and defconfigs, then the peripherals. Each peripheral
  folder adds its own device tree nodes and defconfig options.
- `originals-commits/` in each folder keeps the previous single patch of the subject, made for v6.6.63, which lists the
  original SpacemiT commits.
- Shared code that changed between v6.6.63 and v6.6.166 was merged by hand in 16 files: the changes of both sides were kept.
  Where upstream fixed the same problem differently, the upstream solution was preferred.
- Checked with GCC 14, not on hardware: at the end of every folder the device trees and the code it touches,
  as far as `k1_defconfig` enables it, were compiled. Single patches inside a folder were not built on their own.
- `0042-WIFI-BCMDHD` and `0043-WIFI-RTL8852BS` only compile in an in-tree build (without `O=`).
- `0044-WIFI-RTL8821CS` and `0045-WIFI-RTL8852BE` are not enabled by any built configuration and were not compiled.
- The Realtek Wi-Fi folders and `0053-TOUCHSCREEN` embed binary firmware.

## Subjects

| Folder | Contents | Patches | Size |
|---|---|--:|--:|
| [0001-SOC](0001-SOC/README.md) | SoC family options and the basic drivers under drivers/soc/spacemit. | 7 | 63 kB |
| [0002-RISCV-DOCS](0002-RISCV-DOCS/README.md) | Backport of the upstream move of the RISC-V documentation. | 1 | 0.1 MB |
| [0003-RISCV-ARCH](0003-RISCV-ARCH/README.md) | Upstream backports and K1 specific changes to the RISC-V architecture code. The split follows the purpose of the changes, but several files are touched by more than one of them: treat the folder as a unit. | 13 | 0.3 MB |
| [0004-BUILD-PACKAGING](0004-BUILD-PACKAGING/README.md) | FIT images and Debian packages. | 4 | 28 kB |
| [0005-TIMER](0005-TIMER/README.md) | Timers of the K1 family. | 3 | 26 kB |
| [0006-IRQCHIP](0006-IRQCHIP/README.md) | PLIC changes. | 1 | 4 kB |
| [0007-CLK](0007-CLK/README.md) | Clock controllers of the K1 and K1 Pro. | 6 | 0.2 MB |
| [0008-RESET](0008-RESET/README.md) | Reset controllers of the K1 family. | 5 | 59 kB |
| [0009-PINCTRL-GPIO](0009-PINCTRL-GPIO/README.md) | Pin controllers and GPIO. | 4 | 65 kB |
| [0010-DMA](0010-DMA/README.md) | DMA controllers and bounce buffers. | 6 | 87 kB |
| [0011-POWER-MANAGEMENT](0011-POWER-MANAGEMENT/README.md) | Power domains, suspend and hibernation. | 6 | 63 kB |
| [0012-DTS](0012-DTS/README.md) | Base device trees: CPUs, buses, interrupt, clock, reset, pin and DMA controllers, plus every node other nodes of the base depend on. The remaining nodes are added by the folder of each subject. | 4 | 0.5 MB |
| [0013-DEFCONFIG](0013-DEFCONFIG/README.md) | Base configurations. Options introduced by a subject are enabled by its folder. | 2 | 0.2 MB |
| [0014-I2C](0014-I2C/README.md) | I2C controllers. | 4 | 0.1 MB |
| [0015-PMIC](0015-PMIC/README.md) | Power management ICs: SPM8821, PM853 and SY8810L. | 6 | 97 kB |
| [0016-RTC](0016-RTC/README.md) | Real time clocks. | 4 | 35 kB |
| [0017-CPUFREQ](0017-CPUFREQ/README.md) | CPU frequency scaling. | 6 | 37 kB |
| [0018-THERMAL](0018-THERMAL/README.md) | Thermal sensor and cooling. | 5 | 40 kB |
| [0019-BATTERY-CHARGER](0019-BATTERY-CHARGER/README.md) | Battery gauges and chargers. | 6 | 0.1 MB |
| [0020-REMOTEPROC](0020-REMOTEPROC/README.md) | Mailbox and remote processor (RCPU). | 8 | 86 kB |
| [0021-NVMEM](0021-NVMEM/README.md) | eFuses and EEPROMs. | 3 | 14 kB |
| [0022-CRYPTO](0022-CRYPTO/README.md) | Crypto engine and random number generator. | 4 | 0.1 MB |
| [0023-WATCHDOG](0023-WATCHDOG/README.md) | Watchdog. | 4 | 28 kB |
| [0024-SPI](0024-SPI/README.md) | SPI, QSPI and eSPI controllers and SPI flash. | 7 | 0.2 MB |
| [0025-UART](0025-UART/README.md) | Serial ports. | 5 | 0.2 MB |
| [0026-PWM](0026-PWM/README.md) | PWM controllers. | 5 | 37 kB |
| [0027-SENSORS](0027-SENSORS/README.md) | ADC, light and motion sensors. | 5 | 53 kB |
| [0028-MMC](0028-MMC/README.md) | eMMC, SD and SDIO. | 7 | 0.2 MB |
| [0029-NVME-SATA](0029-NVME-SATA/README.md) | NVMe and SATA. | 3 | 4 kB |
| [0030-PHY](0030-PHY/README.md) | PCIe and USB 3 combo PHY. | 2 | 26 kB |
| [0031-PCIE](0031-PCIE/README.md) | PCIe controllers. | 7 | 90 kB |
| [0032-USB-HOST](0032-USB-HOST/README.md) | USB hosts, dual role controllers and PHYs. | 10 | 0.2 MB |
| [0033-USB-GADGET](0033-USB-GADGET/README.md) | USB device controller and gadget functions. | 9 | 0.2 MB |
| [0034-USB-TYPEC](0034-USB-TYPEC/README.md) | Type-C port controllers and cable detection. | 6 | 91 kB |
| [0035-ETHERNET](0035-ETHERNET/README.md) | Integrated Ethernet controllers and PHYs. | 7 | 0.2 MB |
| [0036-ETHERNET-REALTEK](0036-ETHERNET-REALTEK/README.md) | Out-of-tree Realtek PCIe Ethernet drivers. | 3 | 2.6 MB |
| [0037-USB-NET](0037-USB-NET/README.md) | USB network adapters and modems. | 3 | 0.5 MB |
| [0038-CAN](0038-CAN/README.md) | CAN controllers. | 4 | 50 kB |
| [0039-ETHERCAT](0039-ETHERCAT/README.md) | IgH EtherCAT master. | 6 | 1.6 MB |
| [0040-WIFI-BT](0040-WIFI-BT/README.md) | Power sequencing of Wi-Fi and Bluetooth modules, and changes to mainline drivers. | 6 | 61 kB |
| [0041-WIFI-AIC8800](0041-WIFI-AIC8800/README.md) | Vendor driver for AICSemi AIC8800 chips. | 5 | 2.1 MB |
| [0042-WIFI-BCMDHD](0042-WIFI-BCMDHD/README.md) | Vendor driver for Broadcom full MAC chips. | 4 | 14.2 MB |
| [0043-WIFI-RTL8852BS](0043-WIFI-RTL8852BS/README.md) | Vendor driver for the Realtek RTL8852BS SDIO chip. | 10 | 61.6 MB |
| [0044-WIFI-RTL8821CS](0044-WIFI-RTL8821CS/README.md) | Vendor driver for the Realtek RTL8821CS SDIO chip. | 8 | 31.7 MB |
| [0045-WIFI-RTL8852BE](0045-WIFI-RTL8852BE/README.md) | Vendor driver for the Realtek RTL8852BE PCIe chip. | 10 | 54.5 MB |
| [0046-DISPLAY](0046-DISPLAY/README.md) | Display controller, MIPI DSI, HDMI and panel support. | 10 | 0.8 MB |
| [0047-GPU](0047-GPU/README.md) | PowerVR Rogue driver for the integrated GPU, null display driver, and support for PCIe AMD and Radeon GPUs. | 27 | 11.6 MB |
| [0048-VPU](0048-VPU/README.md) | Video encoder and decoder (Arm Linlon MVX). | 7 | 1.0 MB |
| [0049-JPU](0049-JPU/README.md) | JPEG encoder and decoder. | 3 | 93 kB |
| [0050-V2D](0050-V2D/README.md) | 2D graphics accelerator. | 3 | 0.1 MB |
| [0051-CAMERA](0051-CAMERA/README.md) | Camera sensors interface, ISP, post processor and virtual camera. | 11 | 1.0 MB |
| [0052-AUDIO](0052-AUDIO/README.md) | Sound card, audio interfaces and codecs. | 9 | 0.5 MB |
| [0053-TOUCHSCREEN](0053-TOUCHSCREEN/README.md) | Touchscreen controllers. Some drivers embed controller firmware. | 7 | 2.0 MB |
| [0054-INPUT](0054-INPUT/README.md) | Keys, hall sensor, infrared and lid. | 8 | 53 kB |
| [0055-TCM](0055-TCM/README.md) | Tightly coupled memory of the AI cores. | 3 | 20 kB |
| [0056-PERF](0056-PERF/README.md) | Performance events. | 1 | 21 kB |
| [0057-MISC](0057-MISC/README.md) | Boot time tweaks, log noise and warning fixes. | 5 | 4 kB |
| [0058-RT-LINUX](0058-RT-LINUX/README.md) | Out-of-tree PREEMPT_RT patch. | 1 | 0.5 MB |
