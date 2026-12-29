# HMP (Linux 6.18, SpacemiT K3)

Heterogeneous cores: X100 for regular tasks and A100 for AI tasks.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-soc-spacemit-add-hmp-driver.patch](0001-soc-spacemit-add-hmp-driver.patch) | soc: spacemit: add HMP driver | 5 | 14 kB |
| [0002-riscv-support-different-vector-lengths-and-isas-per-core.patch](0002-riscv-support-different-vector-lengths-and-isas-per-core.patch) | riscv: support different vector lengths and ISAs per core | 3 | 6 kB |
| [0003-sched-restrict-task-affinity-on-hmp-systems.patch](0003-sched-restrict-task-affinity-on-hmp-systems.patch) | sched: restrict task affinity on HMP systems | 4 | 3 kB |
| [0004-genirq-keep-interrupts-on-regular-cores-on-hmp-systems.patch](0004-genirq-keep-interrupts-on-regular-cores-on-hmp-systems.patch) | genirq: keep interrupts on regular cores on HMP systems | 2 | 3 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.18.3, with the list of the
  original SpacemiT commits. It is not in `series`.
