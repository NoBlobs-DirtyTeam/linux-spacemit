# CPUFREQ (Linux 6.6, SpacemiT K1)

CPU frequency scaling.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-opp-support-several-frequency-tables-on-k1.patch](0001-opp-support-several-frequency-tables-on-k1.patch) | OPP: support several frequency tables on K1 | 2 | 5 kB |
| [0002-cpufreq-drop-the-boost-attributes-on-k1.patch](0002-cpufreq-drop-the-boost-attributes-on-k1.patch) | cpufreq: drop the boost attributes on K1 | 2 | 2 kB |
| [0003-cpufreq-dt-share-one-policy-between-all-k1-cpus.patch](0003-cpufreq-dt-share-one-policy-between-all-k1-cpus.patch) | cpufreq: dt: share one policy between all K1 CPUs | 1 | 2 kB |
| [0004-cpufreq-add-spacemit-k1-driver.patch](0004-cpufreq-add-spacemit-k1-driver.patch) | cpufreq: add SpacemiT K1 driver | 4 | 18 kB |
| [0005-riscv-dts-spacemit-describe-cpu-frequency-on-k1-boards.patch](0005-riscv-dts-spacemit-describe-cpu-frequency-on-k1-boards.patch) | riscv: dts: spacemit: describe CPU frequency on K1 boards | 1 | 8 kB |
| [0006-riscv-configs-enable-cpu-frequency-on-k1.patch](0006-riscv-configs-enable-cpu-frequency-on-k1.patch) | riscv: configs: enable CPU frequency on K1 | 5 | 3 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.6.63, with the list of the
  original SpacemiT commits. It is not in `series`.
