# PMIC (Linux 6.6, SpacemiT K1)

Power management ICs: SPM8821, PM853 and SY8810L.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-mfd-add-spacemit-pmic-driver.patch](0001-mfd-add-spacemit-pmic-driver.patch) | mfd: add SpacemiT PMIC driver | 7 | 56 kB |
| [0002-regulator-add-spacemit-pmic-driver.patch](0002-regulator-add-spacemit-pmic-driver.patch) | regulator: add SpacemiT PMIC driver | 3 | 6 kB |
| [0003-regulator-fixed-probe-synchronously-on-spacemit-socs.patch](0003-regulator-fixed-probe-synchronously-on-spacemit-socs.patch) | regulator: fixed: probe synchronously on SpacemiT SoCs | 1 | 1 kB |
| [0004-pinctrl-add-spacemit-pmic-pin-controller-driver.patch](0004-pinctrl-add-spacemit-pmic-pin-controller-driver.patch) | pinctrl: add SpacemiT PMIC pin controller driver | 3 | 14 kB |
| [0005-riscv-dts-spacemit-describe-pmic-on-k1-boards.patch](0005-riscv-dts-spacemit-describe-pmic-on-k1-boards.patch) | riscv: dts: spacemit: describe PMIC on K1 boards | 23 | 17 kB |
| [0006-riscv-configs-enable-pmic-on-k1.patch](0006-riscv-configs-enable-pmic-on-k1.patch) | riscv: configs: enable PMIC on K1 | 5 | 4 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.6.63, with the list of the
  original SpacemiT commits. It is not in `series`.
