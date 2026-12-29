# SPI (Linux 6.6, SpacemiT K1)

SPI, QSPI and eSPI controllers and SPI flash.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-mtd-spi-nor-add-fudan-fm25q64ai3-flash.patch](0001-mtd-spi-nor-add-fudan-fm25q64ai3-flash.patch) | mtd: spi-nor: add Fudan FM25Q64AI3 flash | 4 | 2 kB |
| [0002-spi-add-spacemit-k1-spi-driver.patch](0002-spi-add-spacemit-k1-spi-driver.patch) | spi: add SpacemiT K1 SPI driver | 5 | 56 kB |
| [0003-spi-add-spacemit-k1-qspi-driver.patch](0003-spi-add-spacemit-k1-qspi-driver.patch) | spi: add SpacemiT K1 QSPI driver | 3 | 51 kB |
| [0004-spi-add-designware-enhanced-spi-driver.patch](0004-spi-add-designware-enhanced-spi-driver.patch) | spi: add DesignWare enhanced SPI driver | 5 | 51 kB |
| [0005-riscv-dts-spacemit-add-spi-and-qspi-nodes-for-k1.patch](0005-riscv-dts-spacemit-add-spi-and-qspi-nodes-for-k1.patch) | riscv: dts: spacemit: add SPI and QSPI nodes for K1 | 1 | 4 kB |
| [0006-riscv-dts-spacemit-describe-spi-and-qspi-on-k1-boards.patch](0006-riscv-dts-spacemit-describe-spi-and-qspi-on-k1-boards.patch) | riscv: dts: spacemit: describe SPI and QSPI on K1 boards | 30 | 26 kB |
| [0007-riscv-configs-enable-spi-and-qspi-on-k1.patch](0007-riscv-configs-enable-spi-and-qspi-on-k1.patch) | riscv: configs: enable SPI and QSPI on K1 | 9 | 5 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.6.63, with the list of the
  original SpacemiT commits. It is not in `series`.
