# RISCV-HW-BREAKPOINT (Linux 6.18, SpacemiT K3)

Hardware breakpoints and the Sdtrig extension.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-dt-bindings-riscv-add-sdtrig-and-its-optional-csrs.patch](0001-dt-bindings-riscv-add-sdtrig-and-its-optional-csrs.patch) | dt-bindings: riscv: add Sdtrig and its optional CSRs | 2 | 2 kB |
| [0002-riscv-detect-sdtrig-and-switch-the-scontext-csr.patch](0002-riscv-detect-sdtrig-and-switch-the-scontext-csr.patch) | riscv: detect Sdtrig and switch the scontext CSR | 7 | 12 kB |
| [0003-riscv-add-hardware-breakpoint-support-over-sbi-dbtr.patch](0003-riscv-add-hardware-breakpoint-support-over-sbi-dbtr.patch) | riscv: add hardware breakpoint support over SBI DBTR | 12 | 46 kB |
| [0004-selftests-breakpoints-add-a-risc-v-test.patch](0004-selftests-breakpoints-add-a-risc-v-test.patch) | selftests: breakpoints: add a RISC-V test | 2 | 5 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.18.3, with the list of the
  original SpacemiT commits. It is not in `series`.
