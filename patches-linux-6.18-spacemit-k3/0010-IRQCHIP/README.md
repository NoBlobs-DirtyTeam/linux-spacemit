# IRQCHIP (Linux 6.18, SpacemiT K3)

Advanced interrupt architecture and MSI.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-genirq-matrix-allocate-ranges-of-aligned-interrupts.patch](0001-genirq-matrix-allocate-ranges-of-aligned-interrupts.patch) | genirq/matrix: allocate ranges of aligned interrupts | 3 | 5 kB |
| [0002-irqchip-riscv-imsic-support-multiple-msis-per-pci-device.patch](0002-irqchip-riscv-imsic-support-multiple-msis-per-pci-device.patch) | irqchip/riscv-imsic: support multiple MSIs per PCI device | 6 | 32 kB |
| [0003-irqchip-riscv-aplic-restore-the-state-after-hibernation.patch](0003-irqchip-riscv-aplic-restore-the-state-after-hibernation.patch) | irqchip/riscv-aplic: restore the state after hibernation | 1 | 5 kB |
| [0004-pci-msi-add-a-multi-msi-test-driver.patch](0004-pci-msi-add-a-multi-msi-test-driver.patch) | PCI/MSI: add a multi-MSI test driver | 3 | 15 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.18.3, with the list of the
  original SpacemiT commits. It is not in `series`.
