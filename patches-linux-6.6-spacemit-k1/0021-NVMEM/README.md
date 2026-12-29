# NVMEM (Linux 6.6, SpacemiT K1)

eFuses and EEPROMs.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-nvmem-add-spacemit-efuse-driver.patch](0001-nvmem-add-spacemit-efuse-driver.patch) | nvmem: add SpacemiT eFuse driver | 3 | 6 kB |
| [0002-eeprom-at24-adapt-probing-to-the-k1-board-eeprom.patch](0002-eeprom-at24-adapt-probing-to-the-k1-board-eeprom.patch) | eeprom: at24: adapt probing to the K1 board EEPROM | 1 | 5 kB |
| [0003-riscv-configs-enable-efuse-on-k1.patch](0003-riscv-configs-enable-efuse-on-k1.patch) | riscv: configs: enable eFuse on K1 | 4 | 2 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.6.63, with the list of the
  original SpacemiT commits. It is not in `series`.
