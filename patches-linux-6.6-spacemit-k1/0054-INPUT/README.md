# INPUT (Linux 6.6, SpacemiT K1)

Keys, hall sensor, infrared and lid.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-input-pxa27x-keypad-support-spacemit-k1.patch](0001-input-pxa27x-keypad-support-spacemit-k1.patch) | Input: pxa27x_keypad: support SpacemiT K1 | 1 | 3 kB |
| [0002-input-add-spacemit-pmic-power-key-driver.patch](0002-input-add-spacemit-pmic-power-key-driver.patch) | Input: add SpacemiT PMIC power key driver | 3 | 7 kB |
| [0003-input-add-as1911-hall-sensor-driver.patch](0003-input-add-as1911-hall-sensor-driver.patch) | Input: add AS1911 hall sensor driver | 3 | 5 kB |
| [0004-media-rc-add-spacemit-infrared-receiver-driver.patch](0004-media-rc-add-spacemit-infrared-receiver-driver.patch) | media: rc: add SpacemiT infrared receiver driver | 3 | 12 kB |
| [0005-soc-spacemit-add-lid-control-driver.patch](0005-soc-spacemit-add-lid-control-driver.patch) | soc: spacemit: add lid control driver | 3 | 5 kB |
| [0006-riscv-dts-spacemit-add-keys-and-infrared-nodes-for-k1.patch](0006-riscv-dts-spacemit-add-keys-and-infrared-nodes-for-k1.patch) | riscv: dts: spacemit: add keys and infrared nodes for K1 | 1 | 1 kB |
| [0007-riscv-dts-spacemit-describe-keys-and-infrared-on-k1-boards.patch](0007-riscv-dts-spacemit-describe-keys-and-infrared-on-k1-boards.patch) | riscv: dts: spacemit: describe keys and infrared on K1 boards | 23 | 15 kB |
| [0008-riscv-configs-enable-keys-and-infrared-on-k1.patch](0008-riscv-configs-enable-keys-and-infrared-on-k1.patch) | riscv: configs: enable keys and infrared on K1 | 5 | 5 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.6.63, with the list of the
  original SpacemiT commits. It is not in `series`.
