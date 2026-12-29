# ETHERCAT (Linux 6.12, SpacemiT K3)

IgH EtherCAT master.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-net-ethercat-add-igh-master-headers.patch](0001-net-ethercat-add-igh-master-headers.patch) | net: ethercat: add IgH master headers | 4 | 0.1 MB |
| [0002-net-ethercat-add-igh-master.patch](0002-net-ethercat-add-igh-master.patch) | net: ethercat: add IgH master | 94 | 1.4 MB |
| [0003-net-ethercat-add-generic-device.patch](0003-net-ethercat-add-generic-device.patch) | net: ethercat: add generic device | 5 | 19 kB |
| [0004-net-ethercat-add-k1-emac-device.patch](0004-net-ethercat-add-k1-emac-device.patch) | net: ethercat: add K1 EMAC device | 3 | 67 kB |
| [0005-net-ethercat-add-k3-stmmac-device.patch](0005-net-ethercat-add-k3-stmmac-device.patch) | net: ethercat: add K3 stmmac device | 51 | 0.9 MB |
| [0006-net-ethercat-hook-the-master-into-kbuild.patch](0006-net-ethercat-hook-the-master-into-kbuild.patch) | net: ethercat: hook the master into Kbuild | 4 | 2 kB |
| [0007-riscv-dts-spacemit-add-ethercat-nodes-for-k3.patch](0007-riscv-dts-spacemit-add-ethercat-nodes-for-k3.patch) | riscv: dts: spacemit: add EtherCAT nodes for K3 | 1 | 1 kB |
| [0008-riscv-dts-spacemit-describe-ethercat-on-k3-boards.patch](0008-riscv-dts-spacemit-describe-ethercat-on-k3-boards.patch) | riscv: dts: spacemit: describe EtherCAT on K3 boards | 7 | 4 kB |
| [0009-riscv-configs-enable-ethercat-on-k3.patch](0009-riscv-configs-enable-ethercat-on-k3.patch) | riscv: configs: enable EtherCAT on K3 | 3 | 2 kB |

## Notes

- The K3 device driver is a modified copy of `stmmac`. Here the SpacemiT changes were applied to the `stmmac` of Linux 6.12
  instead of carrying the 6.18 copy, so it has no `stmmac_fpe-ethercat.c` and `stmmac_vlan-ethercat.c`.
