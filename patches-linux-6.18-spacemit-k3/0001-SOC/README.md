# SOC (Linux 6.18, SpacemiT K3)

SoC family options and the basic drivers under drivers/soc/spacemit.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-riscv-add-spacemit-k3-soc-options.patch](0001-riscv-add-spacemit-k3-soc-options.patch) | riscv: add SpacemiT K3 SoC options | 2 | 2 kB |
| [0002-dt-bindings-riscv-spacemit-add-deepcomputing-fml13v05.patch](0002-dt-bindings-riscv-spacemit-add-deepcomputing-fml13v05.patch) | dt-bindings: riscv: spacemit: add DeepComputing FML13V05 | 1 | 1 kB |
| [0003-of-platform-default-to-a-38-bit-dma-mask-on-k3.patch](0003-of-platform-default-to-a-38-bit-dma-mask-on-k3.patch) | of: platform: default to a 38-bit DMA mask on K3 | 1 | 1 kB |
| [0004-mfd-syscon-defer-probing-while-the-syscon-is-missing.patch](0004-mfd-syscon-defer-probing-while-the-syscon-is-missing.patch) | mfd: syscon: defer probing while the syscon is missing | 1 | 1 kB |
| [0005-soc-spacemit-add-driver-directory.patch](0005-soc-spacemit-add-driver-directory.patch) | soc: spacemit: add driver directory | 5 | 2 kB |
| [0006-soc-spacemit-add-socinfo-driver.patch](0006-soc-spacemit-add-socinfo-driver.patch) | soc: spacemit: add socinfo driver | 3 | 7 kB |
| [0007-soc-spacemit-add-reboot-handler.patch](0007-soc-spacemit-add-reboot-handler.patch) | soc: spacemit: add reboot handler | 3 | 5 kB |
| [0008-soc-spacemit-add-ciu-qos-driver.patch](0008-soc-spacemit-add-ciu-qos-driver.patch) | soc: spacemit: add CIU QoS driver | 3 | 16 kB |
| [0009-soc-spacemit-add-ddr-bandwidth-monitor.patch](0009-soc-spacemit-add-ddr-bandwidth-monitor.patch) | soc: spacemit: add DDR bandwidth monitor | 3 | 8 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.18.3, with the list of the
  original SpacemiT commits. It is not in `series`.
