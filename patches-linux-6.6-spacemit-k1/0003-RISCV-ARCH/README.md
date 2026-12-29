# RISCV-ARCH (Linux 6.6, SpacemiT K1)

Upstream backports and K1 specific changes to the RISC-V architecture code. The split follows the
purpose of the changes, but several files are touched by more than one of them: treat the folder as a unit.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-riscv-use-sym-macros-and-linux-export-h-in-assembly.patch](0001-riscv-use-sym-macros-and-linux-export-h-in-assembly.patch) | riscv: use SYM_*() macros and linux/export.h in assembly | 18 | 21 kB |
| [0002-riscv-kexec-clean-up-riscv-kexec-relocate.patch](0002-riscv-kexec-clean-up-riscv-kexec-relocate.patch) | riscv: kexec: clean up riscv_kexec_relocate | 1 | 3 kB |
| [0003-riscv-consolidate-fence-definitions-and-add-zawrs-support.patch](0003-riscv-consolidate-fence-definitions-and-add-zawrs-support.patch) | riscv: consolidate fence definitions and add Zawrs support | 9 | 15 kB |
| [0004-riscv-add-shadow-call-stack-and-separate-irq-stack-support.patch](0004-riscv-add-shadow-call-stack-and-separate-irq-stack-support.patch) | riscv: add shadow call stack and separate IRQ stack support | 11 | 19 kB |
| [0005-riscv-module-add-the-remaining-relocations.patch](0005-riscv-module-add-the-remaining-relocations.patch) | riscv: module: add the remaining relocations | 3 | 34 kB |
| [0006-riscv-rearrange-cpufeature-and-detect-more-isa-extensions.patch](0006-riscv-rearrange-cpufeature-and-detect-more-isa-extensions.patch) | riscv: rearrange cpufeature and detect more ISA extensions | 17 | 51 kB |
| [0007-riscv-hwprobe-export-more-extensions-and-add-which-cpus.patch](0007-riscv-hwprobe-export-more-extensions-and-add-which-cpus.patch) | riscv: hwprobe: export more extensions and add which-cpus | 7 | 27 kB |
| [0008-riscv-support-kernel-mode-vector.patch](0008-riscv-support-kernel-mode-vector.patch) | riscv: support kernel-mode Vector | 16 | 38 kB |
| [0009-riscv-rework-misaligned-access-handling.patch](0009-riscv-rework-misaligned-access-handling.patch) | riscv: rework misaligned access handling | 6 | 27 kB |
| [0010-riscv-bind-ai-tasks-to-ai-cores-on-k1.patch](0010-riscv-bind-ai-tasks-to-ai-cores-on-k1.patch) | riscv: bind AI tasks to AI cores on K1 | 3 | 11 kB |
| [0011-riscv-work-around-the-k1-load-erratum-in-read-once.patch](0011-riscv-work-around-the-k1-load-erratum-in-read-once.patch) | riscv: work around the K1 load erratum in READ_ONCE() | 1 | 2 kB |
| [0012-riscv-support-suspend-cpu-hotplug-and-early-ipis-on-k1.patch](0012-riscv-support-suspend-cpu-hotplug-and-early-ipis-on-k1.patch) | riscv: support suspend, CPU hotplug and early IPIs on K1 | 7 | 9 kB |
| [0013-riscv-miscellaneous-k1-changes.patch](0013-riscv-miscellaneous-k1-changes.patch) | riscv: miscellaneous K1 changes | 5 | 5 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.6.63, with the list of the
  original SpacemiT commits. It is not in `series`.
