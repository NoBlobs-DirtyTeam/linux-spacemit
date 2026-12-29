# INPUT (Linux 6.18, SpacemiT K3)

Touchscreen, power key and infrared.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-input-add-raspberry-pi-ft5426-touchscreen-driver.patch](0001-input-add-raspberry-pi-ft5426-touchscreen-driver.patch) | Input: add Raspberry Pi FT5426 touchscreen driver | 4 | 13 kB |
| [0002-input-add-rpmi-power-key-driver.patch](0002-input-add-rpmi-power-key-driver.patch) | Input: add RPMI power key driver | 3 | 9 kB |
| [0003-media-rc-add-spacemit-infrared-receiver-driver.patch](0003-media-rc-add-spacemit-infrared-receiver-driver.patch) | media: rc: add SpacemiT infrared receiver driver | 3 | 9 kB |
| [0004-riscv-dts-spacemit-add-input-devices-nodes-for-k3.patch](0004-riscv-dts-spacemit-add-input-devices-nodes-for-k3.patch) | riscv: dts: spacemit: add input devices nodes for K3 | 2 | 3 kB |
| [0005-riscv-dts-spacemit-describe-input-devices-on-k3-boards.patch](0005-riscv-dts-spacemit-describe-input-devices-on-k3-boards.patch) | riscv: dts: spacemit: describe input devices on K3 boards | 2 | 2 kB |
| [0006-riscv-configs-enable-input-devices-on-k3.patch](0006-riscv-configs-enable-input-devices-on-k3.patch) | riscv: configs: enable input devices on K3 | 3 | 3 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.18.3, with the list of the
  original SpacemiT commits. It is not in `series`.
