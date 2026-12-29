# EC-KEYBOARD (Linux 6.18, SpacemiT K3)

eSPI, embedded controller and laptop keyboard.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-bus-add-spacemit-k3-espi-driver.patch](0001-bus-add-spacemit-k3-espi-driver.patch) | bus: add SpacemiT K3 eSPI driver | 4 | 76 kB |
| [0002-acpi-add-spacemit-k3-ec-sci-driver.patch](0002-acpi-add-spacemit-k3-ec-sci-driver.patch) | ACPI: add SpacemiT K3 EC SCI driver | 3 | 6 kB |
| [0003-platform-chrome-add-espi-transport-for-the-chromeos-ec.patch](0003-platform-chrome-add-espi-transport-for-the-chromeos-ec.patch) | platform/chrome: add eSPI transport for the ChromeOS EC | 5 | 29 kB |
| [0004-input-cros-ec-keyb-add-function-keys-and-lock-leds.patch](0004-input-cros-ec-keyb-add-function-keys-and-lock-leds.patch) | Input: cros_ec_keyb: add function keys and lock LEDs | 1 | 15 kB |
| [0005-input-i8042-support-acpi-pnp-on-risc-v.patch](0005-input-i8042-support-acpi-pnp-on-risc-v.patch) | Input: i8042: support ACPI PNP on RISC-V | 3 | 5 kB |
| [0006-input-serio-add-spacemit-k3-keyboard-controller-driver.patch](0006-input-serio-add-spacemit-k3-keyboard-controller-driver.patch) | Input: serio: add SpacemiT K3 keyboard controller driver | 3 | 18 kB |
| [0007-riscv-configs-enable-espi-and-ec-on-k3.patch](0007-riscv-configs-enable-espi-and-ec-on-k3.patch) | riscv: configs: enable eSPI and EC on K3 | 3 | 2 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.18.3, with the list of the
  original SpacemiT commits. It is not in `series`.
