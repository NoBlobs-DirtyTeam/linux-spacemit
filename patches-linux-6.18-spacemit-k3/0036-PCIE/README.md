# PCIE (Linux 6.18, SpacemiT K3)

PCIe controllers.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-pci-add-the-spacemit-vendor-id.patch](0001-pci-add-the-spacemit-vendor-id.patch) | PCI: add the SpacemiT vendor ID | 1 | 1 kB |
| [0002-pci-dwc-add-spacemit-k1-host-driver.patch](0002-pci-dwc-add-spacemit-k1-host-driver.patch) | PCI: dwc: add SpacemiT K1 host driver | 3 | 36 kB |
| [0003-pci-dwc-add-spacemit-k3-host-and-endpoint-drivers.patch](0003-pci-dwc-add-spacemit-k3-host-and-endpoint-drivers.patch) | PCI: dwc: add SpacemiT K3 host and endpoint drivers | 6 | 56 kB |
| [0004-misc-add-rt7451-retimer-driver.patch](0004-misc-add-rt7451-retimer-driver.patch) | misc: add RT7451 retimer driver | 3 | 7 kB |
| [0005-riscv-dts-spacemit-add-pcie-nodes-for-k3.patch](0005-riscv-dts-spacemit-add-pcie-nodes-for-k3.patch) | riscv: dts: spacemit: add PCIe nodes for K3 | 1 | 9 kB |
| [0006-riscv-dts-spacemit-describe-pcie-on-k3-boards.patch](0006-riscv-dts-spacemit-describe-pcie-on-k3-boards.patch) | riscv: dts: spacemit: describe PCIe on K3 boards | 13 | 13 kB |
| [0007-riscv-configs-enable-pcie-on-k3.patch](0007-riscv-configs-enable-pcie-on-k3.patch) | riscv: configs: enable PCIe on K3 | 3 | 2 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.18.3, with the list of the
  original SpacemiT commits. It is not in `series`.
