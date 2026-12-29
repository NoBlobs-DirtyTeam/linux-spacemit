# GPU (Linux 6.6, SpacemiT K1)

PowerVR Rogue driver for the integrated GPU, null display driver, and support for PCIe AMD and Radeon
GPUs.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-drm-ttm-allow-write-combined-mappings-on-risc-v.patch](0001-drm-ttm-allow-write-combined-mappings-on-risc-v.patch) | drm/ttm: allow write-combined mappings on RISC-V | 1 | 1 kB |
| [0002-drm-amdgpu-limit-dma-addressing-to-34-bits-on-spacemit-k1.patch](0002-drm-amdgpu-limit-dma-addressing-to-34-bits-on-spacemit-k1.patch) | drm/amdgpu: limit DMA addressing to 34 bits on SpacemiT K1 | 6 | 5 kB |
| [0003-drm-amdgpu-avoid-cached-mappings-on-spacemit-k1.patch](0003-drm-amdgpu-avoid-cached-mappings-on-spacemit-k1.patch) | drm/amdgpu: avoid cached mappings on SpacemiT K1 | 2 | 2 kB |
| [0004-drm-radeon-limit-dma-addressing-to-32-bits.patch](0004-drm-radeon-limit-dma-addressing-to-32-bits.patch) | drm/radeon: limit DMA addressing to 32 bits | 1 | 1 kB |
| [0005-drm-radeon-disable-msi-on-spacemit-k1.patch](0005-drm-radeon-disable-msi-on-spacemit-k1.patch) | drm/radeon: disable MSI on SpacemiT K1 | 1 | 1 kB |
| [0006-drm-radeon-avoid-cached-mappings.patch](0006-drm-radeon-avoid-cached-mappings.patch) | drm/radeon: avoid cached mappings | 1 | 1 kB |
| [0007-drm-img-rogue-add-base-types-and-utilities.patch](0007-drm-img-rogue-add-base-types-and-utilities.patch) | drm/img-rogue: add base types and utilities | 40 | 0.6 MB |
| [0008-drm-img-rogue-add-hardware-definitions.patch](0008-drm-img-rogue-add-hardware-definitions.patch) | drm/img-rogue: add hardware definitions | 24 | 0.9 MB |
| [0009-drm-img-rogue-add-firmware-interface-definitions.patch](0009-drm-img-rogue-add-firmware-interface-definitions.patch) | drm/img-rogue: add firmware interface definitions | 13 | 0.4 MB |
| [0010-drm-img-rogue-add-os-abstraction-layer.patch](0010-drm-img-rogue-add-os-abstraction-layer.patch) | drm/img-rogue: add OS abstraction layer | 49 | 0.7 MB |
| [0011-drm-img-rogue-add-memory-management.patch](0011-drm-img-rogue-add-memory-management.patch) | drm/img-rogue: add memory management | 61 | 1.7 MB |
| [0012-drm-img-rogue-add-transport-layer-and-tracing.patch](0012-drm-img-rogue-add-transport-layer-and-tracing.patch) | drm/img-rogue: add transport layer and tracing | 24 | 0.4 MB |
| [0013-drm-img-rogue-add-synchronisation-primitives-and-fences.patch](0013-drm-img-rogue-add-synchronisation-primitives-and-fences.patch) | drm/img-rogue: add synchronisation primitives and fences | 38 | 0.5 MB |
| [0014-drm-img-rogue-add-device-independent-services.patch](0014-drm-img-rogue-add-device-independent-services.patch) | drm/img-rogue: add device independent services | 47 | 0.9 MB |
| [0015-drm-img-rogue-add-rgx-device-management.patch](0015-drm-img-rogue-add-rgx-device-management.patch) | drm/img-rogue: add RGX device management | 34 | 1.2 MB |
| [0016-drm-img-rogue-add-rgx-command-submission.patch](0016-drm-img-rogue-add-rgx-command-submission.patch) | drm/img-rogue: add RGX command submission | 21 | 0.7 MB |
| [0017-drm-img-rogue-add-rgx-debug-and-profiling.patch](0017-drm-img-rogue-add-rgx-debug-and-profiling.patch) | drm/img-rogue: add RGX debug and profiling | 27 | 0.7 MB |
| [0018-drm-img-rogue-add-user-space-bridge.patch](0018-drm-img-rogue-add-user-space-bridge.patch) | drm/img-rogue: add user space bridge | 72 | 1.2 MB |
| [0019-drm-img-rogue-add-devfreq-based-dvfs.patch](0019-drm-img-rogue-add-devfreq-based-dvfs.patch) | drm/img-rogue: add devfreq based DVFS | 5 | 66 kB |
| [0020-drm-img-rogue-add-drm-and-platform-driver-glue.patch](0020-drm-img-rogue-add-drm-and-platform-driver-glue.patch) | drm/img-rogue: add DRM and platform driver glue | 7 | 72 kB |
| [0021-drm-img-rogue-add-spacemit-k1-platform-support.patch](0021-drm-img-rogue-add-spacemit-k1-platform-support.patch) | drm/img-rogue: add SpacemiT K1 platform support | 5 | 34 kB |
| [0022-drm-img-rogue-hook-the-driver-into-kbuild.patch](0022-drm-img-rogue-hook-the-driver-into-kbuild.patch) | drm/img-rogue: hook the driver into Kbuild | 7 | 27 kB |
| [0023-drm-img-rogue-add-imagination-test-chip-platform-files.patch](0023-drm-img-rogue-add-imagination-test-chip-platform-files.patch) | drm/img-rogue: add Imagination test chip platform files | 48 | 1.4 MB |
| [0024-drm-nulldisp-add-powervr-null-display-driver.patch](0024-drm-nulldisp-add-powervr-null-display-driver.patch) | drm/nulldisp: add PowerVR null display driver | 17 | 0.2 MB |
| [0025-riscv-dts-spacemit-add-gpu-nodes-for-k1.patch](0025-riscv-dts-spacemit-add-gpu-nodes-for-k1.patch) | riscv: dts: spacemit: add GPU nodes for K1 | 1 | 1 kB |
| [0026-riscv-dts-spacemit-describe-gpu-on-k1-boards.patch](0026-riscv-dts-spacemit-describe-gpu-on-k1-boards.patch) | riscv: dts: spacemit: describe GPU on K1 boards | 23 | 13 kB |
| [0027-riscv-configs-enable-gpu-on-k1.patch](0027-riscv-configs-enable-gpu-on-k1.patch) | riscv: configs: enable GPU on K1 | 6 | 4 kB |

## Notes

- Patches 0007 to 0021 only add files that are not built yet. The driver is built from 0022 on.
- 0021 holds the SpacemiT K1 system layer. Changes made by SpacemiT to generic driver files are part of the patches
  adding those files.
- 0023 is never built and can be dropped.
- `CONFIG_POWERVR_DVFS=y` does not compile, neither here nor in the SpacemiT tree: the code needs
  `SUPPORT_LINUX_DVFS`, which the fixed build configuration never defines. No defconfig enables it.
- `originals-commits/` keeps the previous single patch of this subject, made for v6.6.63, with the list of the
  original SpacemiT commits. It is not in `series`.
