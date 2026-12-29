# RISCV-ARCH (Linux 6.12, SpacemiT K1)

Upstream backports and K1 specific changes to the RISC-V architecture code. The split follows the
purpose of the changes, but several files are touched by more than one of them: treat the folder as a unit.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-riscv-consolidate-fence-definitions-and-add-zawrs-support.patch](0001-riscv-consolidate-fence-definitions-and-add-zawrs-support.patch) | riscv: consolidate fence definitions and add Zawrs support | 1 | 2 kB |
| [0002-riscv-add-shadow-call-stack-and-separate-irq-stack-support.patch](0002-riscv-add-shadow-call-stack-and-separate-irq-stack-support.patch) | riscv: add shadow call stack and separate IRQ stack support | 1 | 1 kB |
| [0003-riscv-module-add-the-remaining-relocations.patch](0003-riscv-module-add-the-remaining-relocations.patch) | riscv: module: add the remaining relocations | 1 | 1 kB |
| [0004-riscv-rearrange-cpufeature-and-detect-more-isa-extensions.patch](0004-riscv-rearrange-cpufeature-and-detect-more-isa-extensions.patch) | riscv: rearrange cpufeature and detect more ISA extensions | 4 | 6 kB |
| [0005-riscv-hwprobe-export-more-extensions-and-add-which-cpus.patch](0005-riscv-hwprobe-export-more-extensions-and-add-which-cpus.patch) | riscv: hwprobe: export more extensions and add which-cpus | 1 | 1 kB |
| [0006-riscv-bind-ai-tasks-to-ai-cores-on-k1.patch](0006-riscv-bind-ai-tasks-to-ai-cores-on-k1.patch) | riscv: bind AI tasks to AI cores on K1 | 3 | 6 kB |
| [0007-riscv-work-around-the-k1-load-erratum-in-read-once.patch](0007-riscv-work-around-the-k1-load-erratum-in-read-once.patch) | riscv: work around the K1 load erratum in READ_ONCE() | 1 | 2 kB |
| [0008-riscv-support-suspend-cpu-hotplug-and-early-ipis-on-k1.patch](0008-riscv-support-suspend-cpu-hotplug-and-early-ipis-on-k1.patch) | riscv: support suspend, CPU hotplug and early IPIs on K1 | 7 | 7 kB |
| [0009-riscv-miscellaneous-k1-changes.patch](0009-riscv-miscellaneous-k1-changes.patch) | riscv: miscellaneous K1 changes | 4 | 4 kB |
