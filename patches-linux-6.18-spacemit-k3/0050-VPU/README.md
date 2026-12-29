# VPU (Linux 6.18, SpacemiT K3)

Video encoder and decoder (Arm Linlon MVX).

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-media-spacemit-add-platform-driver-directory.patch](0001-media-spacemit-add-platform-driver-directory.patch) | media: spacemit: add platform driver directory | 4 | 2 kB |
| [0002-media-vpu-k3-add-firmware-and-session-interface.patch](0002-media-vpu-k3-add-firmware-and-session-interface.patch) | media: vpu_k3: add firmware and session interface | 33 | 0.7 MB |
| [0003-media-vpu-k3-add-device-support.patch](0003-media-vpu-k3-add-device-support.patch) | media: vpu_k3: add device support | 16 | 0.1 MB |
| [0004-media-vpu-k3-add-driver-core-and-hook-into-kbuild.patch](0004-media-vpu-k3-add-driver-core-and-hook-into-kbuild.patch) | media: vpu_k3: add driver core and hook into Kbuild | 18 | 0.1 MB |
| [0005-riscv-dts-spacemit-add-vpu-nodes-for-k3.patch](0005-riscv-dts-spacemit-add-vpu-nodes-for-k3.patch) | riscv: dts: spacemit: add VPU nodes for K3 | 1 | 1 kB |
| [0006-riscv-configs-enable-vpu-on-k3.patch](0006-riscv-configs-enable-vpu-on-k3.patch) | riscv: configs: enable VPU on K3 | 3 | 2 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.18.3, with the list of the
  original SpacemiT commits. It is not in `series`.
