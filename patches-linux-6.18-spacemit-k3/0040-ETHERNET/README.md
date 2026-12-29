# ETHERNET (Linux 6.18, SpacemiT K3)

Integrated Ethernet controllers and PHYs.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-net-stmmac-restore-the-receive-state-on-resume.patch](0001-net-stmmac-restore-the-receive-state-on-resume.patch) | net: stmmac: restore the receive state on resume | 14 | 29 kB |
| [0002-net-stmmac-add-spacemit-glue-drivers.patch](0002-net-stmmac-add-spacemit-glue-drivers.patch) | net: stmmac: add SpacemiT glue drivers | 5 | 50 kB |
| [0003-net-stmmac-add-uio-driver.patch](0003-net-stmmac-add-uio-driver.patch) | net: stmmac: add UIO driver | 3 | 40 kB |
| [0004-net-phy-realtek-allow-polling-with-a-wake-interrupt.patch](0004-net-phy-realtek-allow-polling-with-a-wake-interrupt.patch) | net: phy: realtek: allow polling with a wake interrupt | 1 | 2 kB |
| [0005-riscv-dts-spacemit-add-ethernet-nodes-for-k3.patch](0005-riscv-dts-spacemit-add-ethernet-nodes-for-k3.patch) | riscv: dts: spacemit: add Ethernet nodes for K3 | 1 | 5 kB |
| [0006-riscv-dts-spacemit-describe-ethernet-on-k3-boards.patch](0006-riscv-dts-spacemit-describe-ethernet-on-k3-boards.patch) | riscv: dts: spacemit: describe Ethernet on K3 boards | 14 | 30 kB |
| [0007-riscv-configs-enable-ethernet-on-k3.patch](0007-riscv-configs-enable-ethernet-on-k3.patch) | riscv: configs: enable Ethernet on K3 | 3 | 2 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.18.3, with the list of the
  original SpacemiT commits. It is not in `series`.
