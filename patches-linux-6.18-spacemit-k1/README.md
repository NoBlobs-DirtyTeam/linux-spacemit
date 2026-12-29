# SpacemiT K1 patches for Linux 6.18

These patches bring the SpacemiT K1 support of the `k1-bl-v2.2.y` tree (`0faf1c69bee4`, submodule `linux-6.6-spacemit-k1`)
to the original Linux **v6.18.71** (`68322516d397`, submodule `linux-6.18`). This is not a SpacemiT
release: it is a port of the set for v6.6.166 in [`patches-linux-6.6-spacemit-k1`](../patches-linux-6.6-spacemit-k1/README.md), organized in the same way.

**It compiles, but it was never tested on hardware.**

## How to apply

From the root of this repository, create a branch in the `linux-6.18` submodule:

```bash
git -C linux-6.18 switch -c spacemit-k1 v6.18.71
```

```bash
while read -r p; do git -C linux-6.18 apply --index --whitespace=nowarn "$PWD/patches-linux-6.18-spacemit-k1/$p" || break; done < patches-linux-6.18-spacemit-k1/series
```

This stages the result without creating commits. The patches are plain diffs with a description and no mail
headers, so `git am` does not work.

## Notes

- Folders and patches are numbered in the order of application, which is also listed in `series`. Order matters:
  shared files such as Kconfig, Makefiles and device trees are split between subjects.
- Core subjects come first, then the base device trees and defconfigs, then the peripherals. Each peripheral
  folder adds its own device tree nodes and defconfig options.
- The original SpacemiT commits of each subject are listed in the `originals-commits/` folders of
  [`patches-linux-6.6-spacemit-k1`](../patches-linux-6.6-spacemit-k1/README.md).
- Linux 6.18 supports part of the K1 on its own, with other drivers, device trees (`k1-*.dts`) and options
  (`ARCH_SPACEMIT`). They stay as they are and are used by the generic `defconfig`. This set adds the SpacemiT ones next to
  them (`k1-x_*.dts`, `SOC_SPACEMIT_K1X`), which is what `k1_defconfig` enables. Do not enable both in one kernel.
- Drivers were adapted to the kernel interfaces that changed since 6.6. `k1_defconfig` lost the options that no longer
  exist, such as `BPFILTER`, `IP_DCCP`, `NTFS_RW` and `CRYPTO_CFB`, and enables `NETFILTER_XTABLES_LEGACY` to keep the
  classic iptables.
- The compatibility code of the GPU driver comes from the K3 version that SpacemiT published for 6.18, which is the same
  release of the driver.
- The RISC-V changes that SpacemiT had backported to 6.6 and the PREEMPT_RT patch file are not here: this kernel has
  them. `k1_rt_defconfig` enables PREEMPT_RT, but was not compiled.
- Checked with GCC 14, not on hardware: at the end of every folder the device trees and the code it touches,
  as far as `k1_defconfig` enables it, were compiled. Single patches inside a folder were not built on their own.
- `0041-WIFI-BCMDHD` and `0042-WIFI-RTL8852BS` only compile in an in-tree build (without `O=`).
- `0043-WIFI-RTL8821CS` and `0044-WIFI-RTL8852BE` are not enabled by any built configuration and were not compiled.
- The Realtek Wi-Fi folders and `0052-TOUCHSCREEN` embed binary firmware.

## Subjects

| Folder | Contents | Patches | Size |
|---|---|--:|--:|
| [0001-SOC](0001-SOC/README.md) | SoC family options and the basic drivers under drivers/soc/spacemit. | 7 | 64 kB |
| [0002-RISCV-ARCH](0002-RISCV-ARCH/README.md) | Upstream backports and K1 specific changes to the RISC-V architecture code. The split follows the purpose of the changes, but several files are touched by more than one of them: treat the folder as a unit. | 8 | 27 kB |
| [0003-BUILD-PACKAGING](0003-BUILD-PACKAGING/README.md) | FIT images and Debian packages. | 4 | 28 kB |
| [0004-TIMER](0004-TIMER/README.md) | Timers of the K1 family. | 3 | 25 kB |
| [0005-IRQCHIP](0005-IRQCHIP/README.md) | PLIC changes. | 1 | 4 kB |
| [0006-CLK](0006-CLK/README.md) | Clock controllers of the K1 and K1 Pro. | 6 | 0.2 MB |
| [0007-RESET](0007-RESET/README.md) | Reset controllers of the K1 family. | 5 | 59 kB |
| [0008-PINCTRL-GPIO](0008-PINCTRL-GPIO/README.md) | Pin controllers and GPIO. | 4 | 64 kB |
| [0009-DMA](0009-DMA/README.md) | DMA controllers and bounce buffers. | 6 | 87 kB |
| [0010-POWER-MANAGEMENT](0010-POWER-MANAGEMENT/README.md) | Power domains, suspend and hibernation. | 5 | 61 kB |
| [0011-DTS](0011-DTS/README.md) | Base device trees: CPUs, buses, interrupt, clock, reset, pin and DMA controllers, plus every node other nodes of the base depend on. The remaining nodes are added by the folder of each subject. | 4 | 0.5 MB |
| [0012-DEFCONFIG](0012-DEFCONFIG/README.md) | Base configurations. Options introduced by a subject are enabled by its folder. | 2 | 0.2 MB |
| [0013-I2C](0013-I2C/README.md) | I2C controllers. | 4 | 0.1 MB |
| [0014-PMIC](0014-PMIC/README.md) | Power management ICs: SPM8821, PM853 and SY8810L. | 6 | 97 kB |
| [0015-RTC](0015-RTC/README.md) | Real time clocks. | 4 | 34 kB |
| [0016-CPUFREQ](0016-CPUFREQ/README.md) | CPU frequency scaling. | 6 | 36 kB |
| [0017-THERMAL](0017-THERMAL/README.md) | Thermal sensor and cooling. | 5 | 40 kB |
| [0018-BATTERY-CHARGER](0018-BATTERY-CHARGER/README.md) | Battery gauges and chargers. | 6 | 0.1 MB |
| [0019-REMOTEPROC](0019-REMOTEPROC/README.md) | Mailbox and remote processor (RCPU). | 8 | 86 kB |
| [0020-NVMEM](0020-NVMEM/README.md) | eFuses and EEPROMs. | 3 | 13 kB |
| [0021-CRYPTO](0021-CRYPTO/README.md) | Crypto engine and random number generator. | 4 | 0.1 MB |
| [0022-WATCHDOG](0022-WATCHDOG/README.md) | Watchdog. | 4 | 28 kB |
| [0023-SPI](0023-SPI/README.md) | SPI, QSPI and eSPI controllers and SPI flash. | 7 | 0.2 MB |
| [0024-UART](0024-UART/README.md) | Serial ports. | 5 | 0.2 MB |
| [0025-PWM](0025-PWM/README.md) | PWM controllers. | 5 | 37 kB |
| [0026-SENSORS](0026-SENSORS/README.md) | ADC, light and motion sensors. | 5 | 52 kB |
| [0027-MMC](0027-MMC/README.md) | eMMC, SD and SDIO. | 7 | 0.2 MB |
| [0028-NVME-SATA](0028-NVME-SATA/README.md) | NVMe and SATA. | 3 | 3 kB |
| [0029-PHY](0029-PHY/README.md) | PCIe and USB 3 combo PHY. | 2 | 26 kB |
| [0030-PCIE](0030-PCIE/README.md) | PCIe controllers. | 7 | 89 kB |
| [0031-USB-HOST](0031-USB-HOST/README.md) | USB hosts, dual role controllers and PHYs. | 10 | 0.2 MB |
| [0032-USB-GADGET](0032-USB-GADGET/README.md) | USB device controller and gadget functions. | 8 | 0.1 MB |
| [0033-USB-TYPEC](0033-USB-TYPEC/README.md) | Type-C port controllers and cable detection. | 6 | 92 kB |
| [0034-ETHERNET](0034-ETHERNET/README.md) | Integrated Ethernet controllers and PHYs. | 7 | 0.2 MB |
| [0035-ETHERNET-REALTEK](0035-ETHERNET-REALTEK/README.md) | Out-of-tree Realtek PCIe Ethernet drivers. | 3 | 2.6 MB |
| [0036-USB-NET](0036-USB-NET/README.md) | USB network adapters and modems. | 3 | 0.5 MB |
| [0037-CAN](0037-CAN/README.md) | CAN controllers. | 4 | 50 kB |
| [0038-ETHERCAT](0038-ETHERCAT/README.md) | IgH EtherCAT master. | 6 | 1.6 MB |
| [0039-WIFI-BT](0039-WIFI-BT/README.md) | Power sequencing of Wi-Fi and Bluetooth modules, and changes to mainline drivers. | 6 | 60 kB |
| [0040-WIFI-AIC8800](0040-WIFI-AIC8800/README.md) | Vendor driver for AICSemi AIC8800 chips. | 5 | 2.1 MB |
| [0041-WIFI-BCMDHD](0041-WIFI-BCMDHD/README.md) | Vendor driver for Broadcom full MAC chips. | 4 | 14.2 MB |
| [0042-WIFI-RTL8852BS](0042-WIFI-RTL8852BS/README.md) | Vendor driver for the Realtek RTL8852BS SDIO chip. | 10 | 61.6 MB |
| [0043-WIFI-RTL8821CS](0043-WIFI-RTL8821CS/README.md) | Vendor driver for the Realtek RTL8821CS SDIO chip. | 8 | 31.7 MB |
| [0044-WIFI-RTL8852BE](0044-WIFI-RTL8852BE/README.md) | Vendor driver for the Realtek RTL8852BE PCIe chip. | 10 | 54.5 MB |
| [0045-DISPLAY](0045-DISPLAY/README.md) | Display controller, MIPI DSI, HDMI and panel support. | 9 | 0.8 MB |
| [0046-GPU](0046-GPU/README.md) | PowerVR Rogue driver for the integrated GPU, null display driver, and support for PCIe AMD and Radeon GPUs. | 27 | 11.6 MB |
| [0047-VPU](0047-VPU/README.md) | Video encoder and decoder (Arm Linlon MVX). | 7 | 1.0 MB |
| [0048-JPU](0048-JPU/README.md) | JPEG encoder and decoder. | 3 | 93 kB |
| [0049-V2D](0049-V2D/README.md) | 2D graphics accelerator. | 3 | 0.1 MB |
| [0050-CAMERA](0050-CAMERA/README.md) | Camera sensors interface, ISP, post processor and virtual camera. | 11 | 1.0 MB |
| [0051-AUDIO](0051-AUDIO/README.md) | Sound card, audio interfaces and codecs. | 9 | 0.5 MB |
| [0052-TOUCHSCREEN](0052-TOUCHSCREEN/README.md) | Touchscreen controllers. Some drivers embed controller firmware. | 7 | 2.0 MB |
| [0053-INPUT](0053-INPUT/README.md) | Keys, hall sensor, infrared and lid. | 8 | 52 kB |
| [0054-TCM](0054-TCM/README.md) | Tightly coupled memory of the AI cores. | 3 | 20 kB |
| [0055-PERF](0055-PERF/README.md) | Performance events. | 1 | 22 kB |
| [0056-MISC](0056-MISC/README.md) | Boot time tweaks, log noise and warning fixes. | 4 | 3 kB |
