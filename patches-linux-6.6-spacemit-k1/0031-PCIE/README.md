# PCIE (Linux 6.6, SpacemiT K1)

PCIe controllers.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-pci-shrink-a-bridge-window-on-k1-for-amd-gpus.patch](0001-pci-shrink-a-bridge-window-on-k1-for-amd-gpus.patch) | PCI: shrink a bridge window on K1 for AMD GPUs | 1 | 1 kB |
| [0002-pci-dwc-adapt-the-host-setup-to-the-k1-pro.patch](0002-pci-dwc-adapt-the-host-setup-to-the-k1-pro.patch) | PCI: dwc: adapt the host setup to the K1 Pro | 1 | 1 kB |
| [0003-pci-dwc-add-spacemit-k1-driver.patch](0003-pci-dwc-add-spacemit-k1-driver.patch) | PCI: dwc: add SpacemiT K1 driver | 3 | 54 kB |
| [0004-pci-dwc-add-spacemit-k1-pro-driver.patch](0004-pci-dwc-add-spacemit-k1-pro-driver.patch) | PCI: dwc: add SpacemiT K1 Pro driver | 3 | 7 kB |
| [0005-riscv-dts-spacemit-add-pcie-nodes-for-k1.patch](0005-riscv-dts-spacemit-add-pcie-nodes-for-k1.patch) | riscv: dts: spacemit: add PCIe nodes for K1 | 1 | 6 kB |
| [0006-riscv-dts-spacemit-describe-pcie-on-k1-boards.patch](0006-riscv-dts-spacemit-describe-pcie-on-k1-boards.patch) | riscv: dts: spacemit: describe PCIe on K1 boards | 25 | 18 kB |
| [0007-riscv-configs-enable-pcie-on-k1.patch](0007-riscv-configs-enable-pcie-on-k1.patch) | riscv: configs: enable PCIe on K1 | 4 | 2 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.6.63, with the list of the
  original SpacemiT commits. It is not in `series`.
