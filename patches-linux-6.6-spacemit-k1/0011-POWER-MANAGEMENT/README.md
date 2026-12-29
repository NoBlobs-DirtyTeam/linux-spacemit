# POWER-MANAGEMENT (Linux 6.6, SpacemiT K1)

Power domains, suspend and hibernation.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-dt-bindings-pmu-add-spacemit-k1-power-domain-ids.patch](0001-dt-bindings-pmu-add-spacemit-k1-power-domain-ids.patch) | dt-bindings: pmu: add SpacemiT K1 power domain IDs | 1 | 1 kB |
| [0002-pm-wakeirq-allow-choosing-the-trigger-type-on-k1.patch](0002-pm-wakeirq-allow-choosing-the-trigger-type-on-k1.patch) | PM: wakeirq: allow choosing the trigger type on K1 | 2 | 3 kB |
| [0003-pm-hibernate-always-call-the-platform-hooks-on-k1.patch](0003-pm-hibernate-always-call-the-platform-hooks-on-k1.patch) | PM: hibernate: always call the platform hooks on K1 | 1 | 1 kB |
| [0004-cpuidle-riscv-sbi-flush-the-local-cache-before-suspending.patch](0004-cpuidle-riscv-sbi-flush-the-local-cache-before-suspending.patch) | cpuidle: riscv-sbi: flush the local cache before suspending | 1 | 1 kB |
| [0005-soc-spacemit-add-k1-power-domain-driver.patch](0005-soc-spacemit-add-k1-power-domain-driver.patch) | soc: spacemit: add K1 power domain driver | 7 | 43 kB |
| [0006-soc-spacemit-add-k1-suspend-and-hibernation-support.patch](0006-soc-spacemit-add-k1-suspend-and-hibernation-support.patch) | soc: spacemit: add K1 suspend and hibernation support | 7 | 13 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.6.63, with the list of the
  original SpacemiT commits. It is not in `series`.
