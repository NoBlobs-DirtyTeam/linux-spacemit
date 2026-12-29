# NVME-SATA (Linux 6.6, SpacemiT K1)

NVMe and SATA.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-nvme-limit-the-segment-size-on-k1.patch](0001-nvme-limit-the-segment-size-on-k1.patch) | nvme: limit the segment size on K1 | 2 | 1 kB |
| [0002-nvme-pci-report-allocation-and-mapping-failures.patch](0002-nvme-pci-report-allocation-and-mapping-failures.patch) | nvme-pci: report allocation and mapping failures | 1 | 2 kB |
| [0003-ata-libata-pmp-add-a-quirk-for-the-jmicron-jmb585.patch](0003-ata-libata-pmp-add-a-quirk-for-the-jmicron-jmb585.patch) | ata: libata-pmp: add a quirk for the JMicron JMB585 | 1 | 1 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.6.63, with the list of the
  original SpacemiT commits. It is not in `series`.
