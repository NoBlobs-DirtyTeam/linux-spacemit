# POWER-MANAGEMENT (Linux 6.12, SpacemiT K1)

Power domains, suspend and hibernation.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-dt-bindings-pmu-add-spacemit-k1-power-domain-ids.patch](0001-dt-bindings-pmu-add-spacemit-k1-power-domain-ids.patch) | dt-bindings: pmu: add SpacemiT K1 power domain IDs | 1 | 1 kB |
| [0002-pm-wakeirq-allow-choosing-the-trigger-type-on-k1.patch](0002-pm-wakeirq-allow-choosing-the-trigger-type-on-k1.patch) | PM: wakeirq: allow choosing the trigger type on K1 | 2 | 3 kB |
| [0003-pm-hibernate-always-call-the-platform-hooks-on-k1.patch](0003-pm-hibernate-always-call-the-platform-hooks-on-k1.patch) | PM: hibernate: always call the platform hooks on K1 | 1 | 1 kB |
| [0004-soc-spacemit-add-k1-power-domain-driver.patch](0004-soc-spacemit-add-k1-power-domain-driver.patch) | soc: spacemit: add K1 power domain driver | 7 | 44 kB |
| [0005-soc-spacemit-add-k1-suspend-and-hibernation-support.patch](0005-soc-spacemit-add-k1-suspend-and-hibernation-support.patch) | soc: spacemit: add K1 suspend and hibernation support | 7 | 12 kB |

## Notes

- The cache flush before suspending a hart moved to `RISCV-ARCH`: Linux 6.12 suspends through
  `arch/riscv/kernel/suspend.c`.
