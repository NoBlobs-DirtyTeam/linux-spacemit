# SpacemiT K3 patches for Linux 6.12

These patches bring the SpacemiT K3 support of the `k3-br-v1.0.y` tree (`010bb57f2d13`, submodule `linux-6.18-spacemit-k3`)
to the original Linux **v6.12.123** (`013075f5de70`, submodule `linux-6.12`). This is not a SpacemiT
release: it is a port of the set for v6.18.71 in [`patches-linux-6.18-spacemit-k3`](../patches-linux-6.18-spacemit-k3/README.md), organized in the same way.

**It compiles, but it was never tested on hardware.**

## How to apply

From the root of this repository, create a branch in the `linux-6.12` submodule:

```bash
git -C linux-6.12 switch -c spacemit-k3 v6.12.123
```

```bash
while read -r p; do git -C linux-6.12 apply --index --whitespace=nowarn "$PWD/patches-linux-6.12-spacemit-k3/$p" || break; done < patches-linux-6.12-spacemit-k3/series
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
- Linux 6.12 has no SpacemiT drivers and lacks several frameworks used by the K3. The missing parts of Linux 6.18 are included:
  clocks, resets, pin control, GPIO, I2C, SDHCI, the P1 PMIC, the DWC3 glue, the RISC-V IOMMU, RPMI (clocks, interrupts and
  mailbox) and ACPI RIMT.
- Code written for Linux 6.18 was converted to the interfaces of 6.12 (timers, GPIO, DRM, V4L2, PCIe, stmmac, power supply).
- Not included, because Linux 6.12 lacks the code they change or already behaves that way: the K1 device trees, RAID6 with vector
  instructions, the PowerVR mainline driver changes for ACPI, the UVC and FunctionFS gadget changes, the syscon probe
  deferral and the timeout for byte and halfword `cmpxchg` waits.
- IMSIC affinity changes are not deferred to interrupt context as in Linux 6.18. Linux 6.12 behaves the same way without
  these patches.
- Checked with GCC 14, not on hardware: the complete kernel was compiled with `k3_defconfig`, and the device trees were compiled
  at the end of every folder that changes them. The code was compiled folder by folder only for `0019` to `0030` and `0035` to
  `0042`. Single patches inside a folder were not built on their own.
- `0008-FIT-SIGNING-KEYS` contains a **private** RSA key published by SpacemiT: do not use it for secure boot.
- `0058-ROOTFS-BLOB` is a prebuilt binary initramfs. It comes last and can be skipped.
- The RTL8852BS Wi-Fi folder embeds binary firmware. The driver was compiled separately, in an in-tree build (without `O=`).

## Subjects

| Folder | Contents | Patches | Size |
|---|---|--:|--:|
| [0001-SOC](0001-SOC/README.md) | SoC family options and the basic drivers under drivers/soc/spacemit. | 8 | 42 kB |
| [0002-RISCV-CORE](0002-RISCV-CORE/README.md) | Fixes and small K3 changes in the architecture code. | 6 | 13 kB |
| [0003-RISCV-VSTORE-ERRATUM](0003-RISCV-VSTORE-ERRATUM/README.md) | Workaround for the K3 vector store erratum. | 3 | 64 kB |
| [0004-RISCV-HW-BREAKPOINT](0004-RISCV-HW-BREAKPOINT/README.md) | Hardware breakpoints and the Sdtrig extension. | 4 | 69 kB |
| [0005-HMP](0005-HMP/README.md) | Heterogeneous cores: X100 for regular tasks and A100 for AI tasks. | 4 | 27 kB |
| [0006-KVM](0006-KVM/README.md) | Virtualization. | 3 | 30 kB |
| [0007-BUILD-PACKAGING](0007-BUILD-PACKAGING/README.md) | FIT images and Debian packages. | 4 | 47 kB |
| [0008-FIT-SIGNING-KEYS](0008-FIT-SIGNING-KEYS/README.md) | Vendor keys for signed FIT images. | 1 | 5 kB |
| [0009-TIMER](0009-TIMER/README.md) | Timers. | 2 | 24 kB |
| [0010-IRQCHIP](0010-IRQCHIP/README.md) | Advanced interrupt architecture and MSI. | 5 | 80 kB |
| [0011-IOMMU](0011-IOMMU/README.md) | IOMMU. | 2 | 0.1 MB |
| [0012-ACPI](0012-ACPI/README.md) | ACPI platform support. | 5 | 40 kB |
| [0013-CLK](0013-CLK/README.md) | Clock controller. | 4 | 0.2 MB |
| [0014-RESET](0014-RESET/README.md) | Reset controller. | 1 | 34 kB |
| [0015-PINCTRL-GPIO](0015-PINCTRL-GPIO/README.md) | Pin controller and GPIO. | 4 | 0.1 MB |
| [0016-DMA](0016-DMA/README.md) | DMA controllers. | 6 | 0.2 MB |
| [0017-POWER-MANAGEMENT](0017-POWER-MANAGEMENT/README.md) | Power domains and suspend. | 7 | 50 kB |
| [0018-DTS](0018-DTS/README.md) | Base device trees: CPUs, buses, interrupt, clock, reset, pin and DMA controllers, plus every node other nodes of the base depend on. The remaining nodes are added by the folder of each subject. | 3 | 0.4 MB |
| [0019-DEFCONFIG](0019-DEFCONFIG/README.md) | Base configurations. Options introduced by a subject are enabled by its folder. | 2 | 76 kB |
| [0020-I2C](0020-I2C/README.md) | I2C controllers. | 6 | 80 kB |
| [0021-PMIC-RTC](0021-PMIC-RTC/README.md) | Regulators and real time clocks. | 9 | 66 kB |
| [0022-CPUFREQ](0022-CPUFREQ/README.md) | CPU frequency scaling. | 5 | 31 kB |
| [0023-THERMAL-HWMON](0023-THERMAL-HWMON/README.md) | Thermal sensor and fan controller. | 6 | 0.1 MB |
| [0024-REMOTEPROC](0024-REMOTEPROC/README.md) | Mailbox, hardware spinlock and remote processor (RCPU). | 5 | 63 kB |
| [0025-NVMEM](0025-NVMEM/README.md) | eFuses. | 2 | 11 kB |
| [0026-TEE](0026-TEE/README.md) | Trusted execution environment. | 4 | 97 kB |
| [0027-WATCHDOG](0027-WATCHDOG/README.md) | Watchdog. | 3 | 26 kB |
| [0028-SPI](0028-SPI/README.md) | SPI and QSPI controllers. | 7 | 0.1 MB |
| [0029-UART](0029-UART/README.md) | Serial ports. | 4 | 0.1 MB |
| [0030-PWM](0030-PWM/README.md) | PWM controllers. | 3 | 20 kB |
| [0031-SENSORS](0031-SENSORS/README.md) | Light sensors. | 2 | 2 kB |
| [0032-EC-KEYBOARD](0032-EC-KEYBOARD/README.md) | eSPI, embedded controller and laptop keyboard. | 7 | 0.2 MB |
| [0033-MMC](0033-MMC/README.md) | eMMC, SD and SDIO. | 4 | 44 kB |
| [0034-UFS](0034-UFS/README.md) | UFS and RPMB. | 7 | 84 kB |
| [0035-PHY](0035-PHY/README.md) | USB and PCIe PHYs. | 6 | 67 kB |
| [0036-PCIE](0036-PCIE/README.md) | PCIe controllers. | 7 | 0.1 MB |
| [0037-USB-HOST](0037-USB-HOST/README.md) | USB hosts, dual role controllers and storage quirks. | 8 | 73 kB |
| [0038-USB-TYPEC](0038-USB-TYPEC/README.md) | Type-C controllers. | 3 | 42 kB |
| [0039-ETHERNET](0039-ETHERNET/README.md) | Integrated Ethernet controllers and PHYs. | 7 | 0.2 MB |
| [0040-ETHERNET-REALTEK](0040-ETHERNET-REALTEK/README.md) | Out-of-tree Realtek r8127 driver. | 2 | 1.0 MB |
| [0041-CAN](0041-CAN/README.md) | CAN controllers. | 3 | 21 kB |
| [0042-ETHERCAT](0042-ETHERCAT/README.md) | IgH EtherCAT master. | 9 | 2.5 MB |
| [0043-WIFI-BT](0043-WIFI-BT/README.md) | Changes to mainline Wi-Fi and Bluetooth drivers. | 4 | 14 kB |
| [0044-WIFI-AIC8800](0044-WIFI-AIC8800/README.md) | Vendor driver for AICSemi AIC8800 chips. | 5 | 2.5 MB |
| [0045-WIFI-RTL8852BS](0045-WIFI-RTL8852BS/README.md) | Vendor driver for the Realtek RTL8852BS SDIO chip. | 10 | 61.6 MB |
| [0046-AUDIO](0046-AUDIO/README.md) | Sound cards, audio interfaces and codecs. | 6 | 0.1 MB |
| [0047-DISPLAY](0047-DISPLAY/README.md) | Display controller, MIPI DSI, DisplayPort and panel support. | 11 | 1.0 MB |
| [0048-GPU](0048-GPU/README.md) | PowerVR Rogue driver for the integrated GPU, null display driver, changes to the mainline PowerVR driver, and support for PCIe AMD GPUs. | 24 | 11.8 MB |
| [0049-VPU](0049-VPU/README.md) | Video encoder and decoder (Arm Linlon MVX). | 6 | 1.0 MB |
| [0050-V2D](0050-V2D/README.md) | 2D graphics accelerator. | 3 | 0.1 MB |
| [0051-CAMERA](0051-CAMERA/README.md) | CSI receiver and camera sensors. | 6 | 0.5 MB |
| [0052-INPUT](0052-INPUT/README.md) | Touchscreen, power key and infrared. | 6 | 37 kB |
| [0053-TCM](0053-TCM/README.md) | Tightly coupled memory of the AI cores. | 2 | 18 kB |
| [0054-CORESIGHT](0054-CORESIGHT/README.md) | RISC-V instruction trace. | 3 | 96 kB |
| [0055-PERF](0055-PERF/README.md) | RISC-V trace support in perf. | 3 | 0.1 MB |
| [0056-TOOLS-FIXES](0056-TOOLS-FIXES/README.md) | Build fixes for newer toolchains. | 2 | 15 kB |
| [0057-MISC](0057-MISC/README.md) | Log noise. | 1 | 1 kB |
| [0058-ROOTFS-BLOB](0058-ROOTFS-BLOB/README.md) | Prebuilt binary initramfs. Nothing depends on it, so the folder can be skipped. | 1 | 69.8 MB |
