# USB-TYPEC (Linux 6.6, SpacemiT K1)

Type-C port controllers and cable detection.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-usb-typec-add-fusb301-driver.patch](0001-usb-typec-add-fusb301-driver.patch) | usb: typec: add FUSB301 driver | 3 | 35 kB |
| [0002-usb-typec-add-husb239-driver.patch](0002-usb-typec-add-husb239-driver.patch) | usb: typec: add HUSB239 driver | 3 | 40 kB |
| [0003-extcon-add-spacemit-k1-driver.patch](0003-extcon-add-spacemit-k1-driver.patch) | extcon: add SpacemiT K1 driver | 3 | 11 kB |
| [0004-riscv-dts-spacemit-add-type-c-nodes-for-k1.patch](0004-riscv-dts-spacemit-add-type-c-nodes-for-k1.patch) | riscv: dts: spacemit: add Type-C nodes for K1 | 1 | 1 kB |
| [0005-riscv-dts-spacemit-describe-type-c-on-k1-boards.patch](0005-riscv-dts-spacemit-describe-type-c-on-k1-boards.patch) | riscv: dts: spacemit: describe Type-C on K1 boards | 1 | 1 kB |
| [0006-riscv-configs-enable-type-c-on-k1.patch](0006-riscv-configs-enable-type-c-on-k1.patch) | riscv: configs: enable Type-C on K1 | 4 | 3 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.6.63, with the list of the
  original SpacemiT commits. It is not in `series`.
