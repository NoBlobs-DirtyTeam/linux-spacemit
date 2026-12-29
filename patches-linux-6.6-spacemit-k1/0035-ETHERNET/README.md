# ETHERNET (Linux 6.6, SpacemiT K1)

Integrated Ethernet controllers and PHYs.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-net-phy-add-debug-register-access-through-sysfs.patch](0001-net-phy-add-debug-register-access-through-sysfs.patch) | net: phy: add debug register access through sysfs | 1 | 2 kB |
| [0002-net-phy-realtek-add-rtl8211f-led-status-and-wol-support.patch](0002-net-phy-realtek-add-rtl8211f-led-status-and-wol-support.patch) | net: phy: realtek: add RTL8211F LED, status and WOL support | 1 | 8 kB |
| [0003-net-ethernet-add-spacemit-k1-emac-driver.patch](0003-net-ethernet-add-spacemit-k1-emac-driver.patch) | net: ethernet: add SpacemiT K1 EMAC driver | 8 | 0.1 MB |
| [0004-net-stmmac-add-spacemit-k1-pro-glue-drivers.patch](0004-net-stmmac-add-spacemit-k1-pro-glue-drivers.patch) | net: stmmac: add SpacemiT K1 Pro glue drivers | 4 | 21 kB |
| [0005-riscv-dts-spacemit-add-ethernet-nodes-for-k1.patch](0005-riscv-dts-spacemit-add-ethernet-nodes-for-k1.patch) | riscv: dts: spacemit: add Ethernet nodes for K1 | 1 | 3 kB |
| [0006-riscv-dts-spacemit-describe-ethernet-on-k1-boards.patch](0006-riscv-dts-spacemit-describe-ethernet-on-k1-boards.patch) | riscv: dts: spacemit: describe Ethernet on K1 boards | 27 | 46 kB |
| [0007-riscv-configs-enable-ethernet-on-k1.patch](0007-riscv-configs-enable-ethernet-on-k1.patch) | riscv: configs: enable Ethernet on K1 | 12 | 8 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.6.63, with the list of the
  original SpacemiT commits. It is not in `series`.
