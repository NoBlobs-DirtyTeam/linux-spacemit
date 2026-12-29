# RISCV-CORE (Linux 6.18, SpacemiT K3)

Fixes and small K3 changes in the architecture code.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-riscv-cpu-fix-marchid-detection-and-show-the-cpu-model.patch](0001-riscv-cpu-fix-marchid-detection-and-show-the-cpu-model.patch) | riscv: cpu: fix marchid detection and show the CPU model | 1 | 2 kB |
| [0002-riscv-mm-fix-the-linear-mapping-checks.patch](0002-riscv-mm-fix-the-linear-mapping-checks.patch) | riscv: mm: fix the linear mapping checks | 1 | 2 kB |
| [0003-riscv-mm-fix-the-swiotlb-setup-when-dram-starts-above-4-gb.patch](0003-riscv-mm-fix-the-swiotlb-setup-when-dram-starts-above-4-gb.patch) | riscv: mm: fix the swiotlb setup when DRAM starts above 4 GB | 1 | 2 kB |
| [0004-riscv-cmpxchg-wait-with-a-timeout-on-k3.patch](0004-riscv-cmpxchg-wait-with-a-timeout-on-k3.patch) | riscv: cmpxchg: wait with a timeout on K3 | 1 | 2 kB |
| [0005-riscv-pci-allow-write-combining-mmap-of-bars.patch](0005-riscv-pci-allow-write-combining-mmap-of-bars.patch) | riscv: pci: allow write-combining mmap of BARs | 1 | 1 kB |
| [0006-riscv-uaccess-skip-vector-copies-for-uncached-buffers.patch](0006-riscv-uaccess-skip-vector-copies-for-uncached-buffers.patch) | riscv: uaccess: skip vector copies for uncached buffers | 4 | 7 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.18.3, with the list of the
  original SpacemiT commits. It is not in `series`.
