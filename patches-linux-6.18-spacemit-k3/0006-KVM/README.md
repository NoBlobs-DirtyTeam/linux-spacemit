# KVM (Linux 6.18, SpacemiT K3)

Virtualization.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-riscv-kvm-support-sdtrig-scontext-and-hcontext.patch](0001-riscv-kvm-support-sdtrig-scontext-and-hcontext.patch) | riscv: KVM: support Sdtrig, scontext and hcontext | 9 | 15 kB |
| [0002-riscv-kvm-trap-guest-tlb-management-on-k3.patch](0002-riscv-kvm-trap-guest-tlb-management-on-k3.patch) | riscv: KVM: trap guest TLB management on K3 | 7 | 10 kB |
| [0003-kvm-riscv-selftests-add-sdtrig-to-get-reg-list.patch](0003-kvm-riscv-selftests-add-sdtrig-to-get-reg-list.patch) | KVM: riscv: selftests: add Sdtrig to get-reg-list | 1 | 4 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.18.3, with the list of the
  original SpacemiT commits. It is not in `series`.
