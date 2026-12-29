# DTS (Linux 6.6, SpacemiT K1)

Base device trees: CPUs, buses, interrupt, clock, reset, pin and DMA controllers, plus every node other
nodes of the base depend on. The remaining nodes are added by the folder of each subject.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-dt-bindings-add-spacemit-k1-display-mmc-and-usb-definitions.patch](0001-dt-bindings-add-spacemit-k1-display-mmc-and-usb-definitions.patch) | dt-bindings: add SpacemiT K1 display, MMC and USB definitions | 3 | 4 kB |
| [0002-riscv-dts-spacemit-add-k1-pro-device-trees.patch](0002-riscv-dts-spacemit-add-k1-pro-device-trees.patch) | riscv: dts: spacemit: add K1 Pro device trees | 8 | 34 kB |
| [0003-riscv-dts-spacemit-add-k1-soc-device-tree.patch](0003-riscv-dts-spacemit-add-k1-soc-device-tree.patch) | riscv: dts: spacemit: add K1 SoC device tree | 4 | 83 kB |
| [0004-riscv-dts-spacemit-add-k1-boards.patch](0004-riscv-dts-spacemit-add-k1-boards.patch) | riscv: dts: spacemit: add K1 boards | 57 | 0.4 MB |

## Notes

- `originals-commits/` keeps the complete previous patch, made for v6.6.63 before its contents were spread over the
  subjects, with the list of the original SpacemiT commits. It is not in `series`.
