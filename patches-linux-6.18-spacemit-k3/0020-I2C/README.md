# I2C (Linux 6.18, SpacemiT K3)

I2C controllers.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-dt-bindings-i2c-spacemit-document-spacemit-sda-glitch-nofix.patch](0001-dt-bindings-i2c-spacemit-document-spacemit-sda-glitch-nofix.patch) | dt-bindings: i2c: spacemit: document spacemit,sda-glitch-nofix | 1 | 1 kB |
| [0002-i2c-spacemit-support-k3-acpi-and-target-mode.patch](0002-i2c-spacemit-support-k3-acpi-and-target-mode.patch) | i2c: spacemit: support K3, ACPI and target mode | 2 | 23 kB |
| [0003-i2c-add-k3-cluster-server-target-driver.patch](0003-i2c-add-k3-cluster-server-target-driver.patch) | i2c: add K3 cluster server target driver | 3 | 14 kB |
| [0004-riscv-dts-spacemit-add-i2c-nodes-for-k3.patch](0004-riscv-dts-spacemit-add-i2c-nodes-for-k3.patch) | riscv: dts: spacemit: add I2C nodes for K3 | 2 | 8 kB |
| [0005-riscv-dts-spacemit-describe-i2c-on-k3-boards.patch](0005-riscv-dts-spacemit-describe-i2c-on-k3-boards.patch) | riscv: dts: spacemit: describe I2C on K3 boards | 20 | 22 kB |
| [0006-riscv-configs-enable-i2c-on-k3.patch](0006-riscv-configs-enable-i2c-on-k3.patch) | riscv: configs: enable I2C on K3 | 2 | 1 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.18.3, with the list of the
  original SpacemiT commits. It is not in `series`.
