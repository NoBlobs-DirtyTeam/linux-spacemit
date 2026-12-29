# ACPI (Linux 6.18, SpacemiT K3)

ACPI platform support.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-acpi-risc-v-skip-implicit-interrupt-dependencies-for-pnp.patch](0001-acpi-risc-v-skip-implicit-interrupt-dependencies-for-pnp.patch) | ACPI: RISC-V: skip implicit interrupt dependencies for PNP | 2 | 3 kB |
| [0002-acpi-scan-add-the-k3-espi-controller-to-the-indirect-i-o-hosts.patch](0002-acpi-scan-add-the-k3-espi-controller-to-the-indirect-i-o-hosts.patch) | ACPI: scan: add the K3 eSPI controller to the indirect I/O hosts | 1 | 1 kB |
| [0003-acpi-ec-translate-i-o-ports-through-logic-pio.patch](0003-acpi-ec-translate-i-o-ports-through-logic-pio.patch) | ACPI: EC: translate I/O ports through logic PIO | 3 | 8 kB |
| [0004-acpi-pci-add-k3-ecam-quirks.patch](0004-acpi-pci-add-k3-ecam-quirks.patch) | ACPI: PCI: add K3 ECAM quirks | 3 | 2 kB |

## Notes

- The LPI timer context and `efivar_entry_get()` fixes of the SpacemiT tree are not here: v6.18.71 already has them.
  The same goes for the change that deferred device power initialization, solved differently upstream.
- `originals-commits/` keeps the previous single patch of this subject, made for v6.18.3, with the list of the
  original SpacemiT commits. It is not in `series`.
