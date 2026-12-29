# THERMAL-HWMON (Linux 6.18, SpacemiT K3)

Thermal sensor and fan controller.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-thermal-add-spacemit-k3-sensor-driver.patch](0001-thermal-add-spacemit-k3-sensor-driver.patch) | thermal: add SpacemiT K3 sensor driver | 4 | 31 kB |
| [0002-dt-bindings-hwmon-add-sensylink-ctf2301.patch](0002-dt-bindings-hwmon-add-sensylink-ctf2301.patch) | dt-bindings: hwmon: add Sensylink CTF2301 | 1 | 2 kB |
| [0003-hwmon-add-ctf2301-fan-controller-driver.patch](0003-hwmon-add-ctf2301-fan-controller-driver.patch) | hwmon: add CTF2301 fan controller driver | 3 | 14 kB |
| [0004-riscv-dts-spacemit-add-thermal-and-fan-nodes-for-k3.patch](0004-riscv-dts-spacemit-add-thermal-and-fan-nodes-for-k3.patch) | riscv: dts: spacemit: add thermal and fan nodes for K3 | 1 | 2 kB |
| [0005-riscv-dts-spacemit-describe-thermal-and-fan-on-k3-boards.patch](0005-riscv-dts-spacemit-describe-thermal-and-fan-on-k3-boards.patch) | riscv: dts: spacemit: describe thermal and fan on K3 boards | 13 | 64 kB |
| [0006-riscv-configs-enable-thermal-and-fan-on-k3.patch](0006-riscv-configs-enable-thermal-and-fan-on-k3.patch) | riscv: configs: enable thermal and fan on K3 | 3 | 2 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.18.3, with the list of the
  original SpacemiT commits. It is not in `series`.
