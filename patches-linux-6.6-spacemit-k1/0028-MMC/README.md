# MMC (Linux 6.6, SpacemiT K1)

eMMC, SD and SDIO.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-mmc-core-sdhci-add-hooks-for-spacemit-k1.patch](0001-mmc-core-sdhci-add-hooks-for-spacemit-k1.patch) | mmc: core, sdhci: add hooks for SpacemiT K1 | 8 | 10 kB |
| [0002-mmc-sdhci-of-k1x-add-spacemit-k1-driver.patch](0002-mmc-sdhci-of-k1x-add-spacemit-k1-driver.patch) | mmc: sdhci-of-k1x: add SpacemiT K1 driver | 4 | 67 kB |
| [0003-mmc-sdhci-of-k1pro-add-spacemit-k1-pro-driver.patch](0003-mmc-sdhci-of-k1pro-add-spacemit-k1-pro-driver.patch) | mmc: sdhci-of-k1pro: add SpacemiT K1 Pro driver | 3 | 13 kB |
| [0004-mmc-sdhci-pstore-write-panic-logs-to-emmc-on-k1.patch](0004-mmc-sdhci-pstore-write-panic-logs-to-emmc-on-k1.patch) | mmc: sdhci, pstore: write panic logs to eMMC on K1 | 6 | 37 kB |
| [0005-riscv-dts-spacemit-add-mmc-nodes-for-k1.patch](0005-riscv-dts-spacemit-add-mmc-nodes-for-k1.patch) | riscv: dts: spacemit: add MMC nodes for K1 | 1 | 3 kB |
| [0006-riscv-dts-spacemit-describe-mmc-on-k1-boards.patch](0006-riscv-dts-spacemit-describe-mmc-on-k1-boards.patch) | riscv: dts: spacemit: describe MMC on K1 boards | 30 | 62 kB |
| [0007-riscv-configs-enable-mmc-on-k1.patch](0007-riscv-configs-enable-mmc-on-k1.patch) | riscv: configs: enable MMC on K1 | 12 | 6 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.6.63, with the list of the
  original SpacemiT commits. It is not in `series`.
