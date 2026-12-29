# DTS (Linux 6.18, SpacemiT K3)

Base device trees: CPUs, buses, interrupt, clock, reset, pin and DMA controllers, plus every node other
nodes of the base depend on. The remaining nodes are added by the folder of each subject.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-dt-bindings-add-spacemit-k3-display-definitions.patch](0001-dt-bindings-add-spacemit-k3-display-definitions.patch) | dt-bindings: add SpacemiT K3 display definitions | 1 | 2 kB |
| [0002-riscv-dts-spacemit-update-k1-device-trees.patch](0002-riscv-dts-spacemit-update-k1-device-trees.patch) | riscv: dts: spacemit: update K1 device trees | 3 | 3 kB |
| [0003-riscv-dts-spacemit-add-k3-soc-device-tree.patch](0003-riscv-dts-spacemit-add-k3-soc-device-tree.patch) | riscv: dts: spacemit: add K3 SoC device tree | 10 | 0.2 MB |
| [0004-riscv-dts-spacemit-add-k3-boards.patch](0004-riscv-dts-spacemit-add-k3-boards.patch) | riscv: dts: spacemit: add K3 boards | 29 | 0.2 MB |

## Notes

- `originals-commits/` keeps the complete previous patch, made for v6.18.3 before its contents were spread over the
  subjects, with the list of the original SpacemiT commits. It is not in `series`.
