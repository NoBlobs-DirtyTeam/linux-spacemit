# SpacemiT K3 patches for Linux 7.3

These patches bring the SpacemiT K3 support of the `k3-br-v1.0.y` tree (`010bb57f2d13`, submodule `linux-6.18-spacemit-k3`)
to the original Linux **v7.3.11** (`5e357b17c0c2`, submodule `linux-7.3`). This is not a SpacemiT
release: it is a port of the set for v6.18.71 in [`patches-linux-6.18-spacemit-k3`](../patches-linux-6.18-spacemit-k3/README.md), organized in the same way.

**It compiles, but it was never tested on hardware.**

## How to apply

From the root of this repository, create a branch in the `linux-7.3` submodule:

```bash
git -C linux-7.3 switch -c spacemit-k3 v7.3.11
```

```bash
while read -r p; do git -C linux-7.3 apply --index --whitespace=nowarn "$PWD/patches-linux-7.3-spacemit-k3/$p" || break; done < patches-linux-7.3-spacemit-k3/series
```

This stages the result without creating commits. The patches are plain diffs with a description and no mail
headers, so `git am` does not work.

## Notes

- Folders and patches are numbered in the order of application, which is also listed in `series`. Order matters:
  shared files such as Kconfig, Makefiles and device trees are split between subjects.
- Core subjects come first, then the base device trees and defconfigs, then the peripherals. Each peripheral
  folder adds its own device tree nodes and defconfig options.
- The original SpacemiT commits of each subject are listed in the `originals-commits/` folders of
  [`patches-linux-6.18-spacemit-k3`](../patches-linux-6.18-spacemit-k3/README.md).
- Linux 7.3 already supports part of the K3, with other device tree bindings. This set uses the SpacemiT drivers, bindings
  and device trees where both exist (clocks, pin control, GPIO, I2C, SPI, PCIe, SDHCI, PHYs, regulators, resets, sound).
  Boards that rely on the upstream K1 or K3 device trees may lose features with these patches applied.
- Fixes that Linux 7.3 already has are not here, so the set has fewer patches than the one for 6.18.
- With the K3 vector store erratum workaround enabled, the RAID6 recovery and the AES, GHASH and SM3 library code using
  vector instructions are turned off on K3, because Linux 7.3 rewrote them and they were not adapted.
- Checked with GCC 14, not on hardware: at the end of every folder the device trees and the code it touches,
  as far as `k3_defconfig` enables it, were compiled. Single patches inside a folder were not built on their own.
- `0008-FIT-SIGNING-KEYS` contains a **private** RSA key published by SpacemiT: do not use it for secure boot.
- `0058-ROOTFS-BLOB` is a prebuilt binary initramfs. It comes last and can be skipped.
- The RTL8852BS Wi-Fi folder embeds binary firmware. The driver was compiled separately, in an in-tree build (without `O=`).

## Subjects

| Folder | Contents | Patches | Size |
|---|---|--:|--:|
| [0001-SOC](0001-SOC/README.md) | SoC family options and the basic drivers under drivers/soc/spacemit. | 7 | 41 kB |
| [0002-RISCV-CORE](0002-RISCV-CORE/README.md) | Fixes and small K3 changes in the architecture code. | 5 | 13 kB |
| [0003-RISCV-VSTORE-ERRATUM](0003-RISCV-VSTORE-ERRATUM/README.md) | Workaround for the K3 vector store erratum. | 5 | 58 kB |
| [0004-RISCV-HW-BREAKPOINT](0004-RISCV-HW-BREAKPOINT/README.md) | Hardware breakpoints and the Sdtrig extension. | 4 | 64 kB |
| [0005-HMP](0005-HMP/README.md) | Heterogeneous cores: X100 for regular tasks and A100 for AI tasks. | 4 | 27 kB |
| [0006-KVM](0006-KVM/README.md) | Virtualization. | 3 | 30 kB |
| [0007-BUILD-PACKAGING](0007-BUILD-PACKAGING/README.md) | FIT images and Debian packages. | 4 | 48 kB |
| [0008-FIT-SIGNING-KEYS](0008-FIT-SIGNING-KEYS/README.md) | Vendor keys for signed FIT images. | 1 | 5 kB |
| [0009-TIMER](0009-TIMER/README.md) | Timers. | 2 | 24 kB |
| [0010-IRQCHIP](0010-IRQCHIP/README.md) | Advanced interrupt architecture and MSI. | 4 | 56 kB |
| [0011-IOMMU](0011-IOMMU/README.md) | IOMMU. | 3 | 21 kB |
| [0012-ACPI](0012-ACPI/README.md) | ACPI platform support. | 4 | 13 kB |
| [0013-CLK](0013-CLK/README.md) | Clock controller. | 3 | 0.1 MB |
| [0014-RESET](0014-RESET/README.md) | Reset controller. | 1 | 35 kB |
| [0015-PINCTRL-GPIO](0015-PINCTRL-GPIO/README.md) | Pin controller and GPIO. | 3 | 76 kB |
| [0016-DMA](0016-DMA/README.md) | DMA controllers. | 6 | 0.1 MB |
| [0017-POWER-MANAGEMENT](0017-POWER-MANAGEMENT/README.md) | Power domains and suspend. | 7 | 44 kB |
| [0018-DTS](0018-DTS/README.md) | Base device trees: CPUs, buses, interrupt, clock, reset, pin and DMA controllers, plus every node other nodes of the base depend on. The remaining nodes are added by the folder of each subject. | 3 | 0.4 MB |
| [0019-DEFCONFIG](0019-DEFCONFIG/README.md) | Base configurations. Options introduced by a subject are enabled by its folder. | 2 | 76 kB |
| [0020-I2C](0020-I2C/README.md) | I2C controllers. | 6 | 82 kB |
| [0021-PMIC-RTC](0021-PMIC-RTC/README.md) | Regulators and real time clocks. | 8 | 55 kB |
| [0022-CPUFREQ](0022-CPUFREQ/README.md) | CPU frequency scaling. | 5 | 31 kB |
| [0023-THERMAL-HWMON](0023-THERMAL-HWMON/README.md) | Thermal sensor and fan controller. | 6 | 0.1 MB |
| [0024-REMOTEPROC](0024-REMOTEPROC/README.md) | Mailbox, hardware spinlock and remote processor (RCPU). | 5 | 63 kB |
| [0025-NVMEM](0025-NVMEM/README.md) | eFuses. | 2 | 11 kB |
| [0026-TEE](0026-TEE/README.md) | Trusted execution environment. | 3 | 58 kB |
| [0027-WATCHDOG](0027-WATCHDOG/README.md) | Watchdog. | 3 | 26 kB |
| [0028-SPI](0028-SPI/README.md) | SPI and QSPI controllers. | 5 | 99 kB |
| [0029-UART](0029-UART/README.md) | Serial ports. | 4 | 0.1 MB |
| [0030-PWM](0030-PWM/README.md) | PWM controllers. | 3 | 20 kB |
| [0031-SENSORS](0031-SENSORS/README.md) | Light sensors. | 2 | 2 kB |
| [0032-EC-KEYBOARD](0032-EC-KEYBOARD/README.md) | eSPI, embedded controller and laptop keyboard. | 7 | 0.2 MB |
| [0033-MMC](0033-MMC/README.md) | eMMC, SD and SDIO. | 3 | 48 kB |
| [0034-UFS](0034-UFS/README.md) | UFS and RPMB. | 6 | 64 kB |
| [0035-PHY](0035-PHY/README.md) | USB and PCIe PHYs. | 6 | 61 kB |
| [0036-PCIE](0036-PCIE/README.md) | PCIe controllers. | 6 | 0.1 MB |
| [0037-USB-HOST](0037-USB-HOST/README.md) | USB hosts, dual role controllers and storage quirks. | 8 | 60 kB |
| [0038-USB-GADGET](0038-USB-GADGET/README.md) | Gadget functions. | 1 | 1 kB |
| [0039-USB-TYPEC](0039-USB-TYPEC/README.md) | Type-C controllers. | 3 | 43 kB |
| [0040-ETHERNET](0040-ETHERNET/README.md) | Integrated Ethernet controllers and PHYs. | 7 | 0.2 MB |
| [0041-ETHERNET-REALTEK](0041-ETHERNET-REALTEK/README.md) | Out-of-tree Realtek r8127 driver. | 3 | 1.0 MB |
| [0042-CAN](0042-CAN/README.md) | CAN controllers. | 3 | 21 kB |
| [0043-ETHERCAT](0043-ETHERCAT/README.md) | IgH EtherCAT master. | 9 | 2.5 MB |
| [0044-WIFI-BT](0044-WIFI-BT/README.md) | Changes to mainline Wi-Fi and Bluetooth drivers. | 2 | 9 kB |
| [0045-WIFI-AIC8800](0045-WIFI-AIC8800/README.md) | Vendor driver for AICSemi AIC8800 chips. | 6 | 2.6 MB |
| [0046-WIFI-RTL8852BS](0046-WIFI-RTL8852BS/README.md) | Vendor driver for the Realtek RTL8852BS SDIO chip. | 10 | 61.6 MB |
| [0047-AUDIO](0047-AUDIO/README.md) | Sound cards, audio interfaces and codecs. | 5 | 94 kB |
| [0048-DISPLAY](0048-DISPLAY/README.md) | Display controller, MIPI DSI, DisplayPort and panel support. | 10 | 1.0 MB |
| [0049-GPU](0049-GPU/README.md) | PowerVR Rogue driver for the integrated GPU, null display driver, changes to the mainline PowerVR driver, and support for PCIe AMD GPUs. | 24 | 11.9 MB |
| [0050-VPU](0050-VPU/README.md) | Video encoder and decoder (Arm Linlon MVX). | 6 | 1.0 MB |
| [0051-V2D](0051-V2D/README.md) | 2D graphics accelerator. | 3 | 0.1 MB |
| [0052-CAMERA](0052-CAMERA/README.md) | CSI receiver and camera sensors. | 6 | 0.5 MB |
| [0053-INPUT](0053-INPUT/README.md) | Touchscreen, power key and infrared. | 6 | 38 kB |
| [0054-TCM](0054-TCM/README.md) | Tightly coupled memory of the AI cores. | 2 | 18 kB |
| [0055-CORESIGHT](0055-CORESIGHT/README.md) | RISC-V instruction trace. | 3 | 99 kB |
| [0056-PERF](0056-PERF/README.md) | RISC-V trace support in perf. | 3 | 0.1 MB |
| [0057-TOOLS-FIXES](0057-TOOLS-FIXES/README.md) | Build fixes for newer toolchains. | 1 | 1 kB |
| [0058-ROOTFS-BLOB](0058-ROOTFS-BLOB/README.md) | Prebuilt binary initramfs. Nothing depends on it, so the folder can be skipped. | 1 | 69.8 MB |
