# UART (Linux 6.6, SpacemiT K1)

Serial ports.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-serial-add-spacemit-k1-driver.patch](0001-serial-add-spacemit-k1-driver.patch) | serial: add SpacemiT K1 driver | 3 | 69 kB |
| [0002-serial-add-wk2xxx-spi-to-uart-driver.patch](0002-serial-add-wk2xxx-spi-to-uart-driver.patch) | serial: add WK2xxx SPI to UART driver | 3 | 64 kB |
| [0003-riscv-dts-spacemit-add-uart-nodes-for-k1.patch](0003-riscv-dts-spacemit-add-uart-nodes-for-k1.patch) | riscv: dts: spacemit: add UART nodes for K1 | 1 | 7 kB |
| [0004-riscv-dts-spacemit-describe-uart-on-k1-boards.patch](0004-riscv-dts-spacemit-describe-uart-on-k1-boards.patch) | riscv: dts: spacemit: describe UART on K1 boards | 31 | 21 kB |
| [0005-riscv-configs-enable-uart-on-k1.patch](0005-riscv-configs-enable-uart-on-k1.patch) | riscv: configs: enable UART on K1 | 8 | 5 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.6.63, with the list of the
  original SpacemiT commits. It is not in `series`.
