# CPUFREQ (Linux 6.18, SpacemiT K3)

CPU frequency scaling.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-opp-simplify-the-ceil-frequency-lookup-on-spacemit-socs.patch](0001-opp-simplify-the-ceil-frequency-lookup-on-spacemit-socs.patch) | OPP: simplify the ceil frequency lookup on SpacemiT SoCs | 1 | 1 kB |
| [0002-cpufreq-dt-export-hooks-for-the-k3-driver.patch](0002-cpufreq-dt-export-hooks-for-the-k3-driver.patch) | cpufreq: dt: export hooks for the K3 driver | 3 | 3 kB |
| [0003-cpufreq-add-spacemit-k3-driver.patch](0003-cpufreq-add-spacemit-k3-driver.patch) | cpufreq: add SpacemiT K3 driver | 3 | 12 kB |
| [0004-riscv-dts-spacemit-describe-cpu-frequency-on-k3-boards.patch](0004-riscv-dts-spacemit-describe-cpu-frequency-on-k3-boards.patch) | riscv: dts: spacemit: describe CPU frequency on K3 boards | 1 | 13 kB |
| [0005-riscv-configs-enable-cpu-frequency-on-k3.patch](0005-riscv-configs-enable-cpu-frequency-on-k3.patch) | riscv: configs: enable CPU frequency on K3 | 3 | 2 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.18.3, with the list of the
  original SpacemiT commits. It is not in `series`.
