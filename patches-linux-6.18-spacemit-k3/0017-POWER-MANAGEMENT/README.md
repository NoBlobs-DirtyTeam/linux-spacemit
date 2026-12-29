# POWER-MANAGEMENT (Linux 6.18, SpacemiT K3)

Power domains and suspend.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-dt-bindings-pmu-add-spacemit-k3-power-domain-ids.patch](0001-dt-bindings-pmu-add-spacemit-k3-power-domain-ids.patch) | dt-bindings: pmu: add SpacemiT K3 power domain IDs | 1 | 1 kB |
| [0002-mailbox-riscv-rpmi-add-voltage-and-device-power-services.patch](0002-mailbox-riscv-rpmi-add-voltage-and-device-power-services.patch) | mailbox: riscv-rpmi: add voltage and device power services | 1 | 2 kB |
| [0003-syscore-add-register-syscore-ops-first.patch](0003-syscore-add-register-syscore-ops-first.patch) | syscore: add register_syscore_ops_first() | 2 | 2 kB |
| [0004-riscv-flush-the-local-caches-when-a-k3-cpu-goes-down.patch](0004-riscv-flush-the-local-caches-when-a-k3-cpu-goes-down.patch) | riscv: flush the local caches when a K3 CPU goes down | 4 | 4 kB |
| [0005-soc-spacemit-add-k3-power-domain-driver.patch](0005-soc-spacemit-add-k3-power-domain-driver.patch) | soc: spacemit: add K3 power domain driver | 6 | 23 kB |
| [0006-soc-spacemit-restore-interrupt-affinity-after-suspend.patch](0006-soc-spacemit-restore-interrupt-affinity-after-suspend.patch) | soc: spacemit: restore interrupt affinity after suspend | 4 | 6 kB |
| [0007-soc-spacemit-add-power-key-monitor.patch](0007-soc-spacemit-add-power-key-monitor.patch) | soc: spacemit: add power key monitor | 3 | 6 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.18.3, with the list of the
  original SpacemiT commits. It is not in `series`.
