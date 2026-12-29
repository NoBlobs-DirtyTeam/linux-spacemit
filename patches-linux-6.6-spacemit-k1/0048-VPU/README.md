# VPU (Linux 6.6, SpacemiT K1)

Video encoder and decoder (Arm Linlon MVX).

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-media-spacemit-add-platform-driver-directory.patch](0001-media-spacemit-add-platform-driver-directory.patch) | media: spacemit: add platform driver directory | 4 | 2 kB |
| [0002-media-vpu-k1x-add-firmware-and-session-interface.patch](0002-media-vpu-k1x-add-firmware-and-session-interface.patch) | media: vpu_k1x: add firmware and session interface | 31 | 0.6 MB |
| [0003-media-vpu-k1x-add-device-support.patch](0003-media-vpu-k1x-add-device-support.patch) | media: vpu_k1x: add device support | 16 | 0.1 MB |
| [0004-media-vpu-k1x-add-driver-core-and-hook-into-kbuild.patch](0004-media-vpu-k1x-add-driver-core-and-hook-into-kbuild.patch) | media: vpu_k1x: add driver core and hook into Kbuild | 20 | 0.3 MB |
| [0005-riscv-dts-spacemit-add-vpu-nodes-for-k1.patch](0005-riscv-dts-spacemit-add-vpu-nodes-for-k1.patch) | riscv: dts: spacemit: add VPU nodes for K1 | 1 | 1 kB |
| [0006-riscv-dts-spacemit-describe-vpu-on-k1-boards.patch](0006-riscv-dts-spacemit-describe-vpu-on-k1-boards.patch) | riscv: dts: spacemit: describe VPU on K1 boards | 4 | 2 kB |
| [0007-riscv-configs-enable-vpu-on-k1.patch](0007-riscv-configs-enable-vpu-on-k1.patch) | riscv: configs: enable VPU on K1 | 6 | 4 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.6.63, with the list of the
  original SpacemiT commits. It is not in `series`.
