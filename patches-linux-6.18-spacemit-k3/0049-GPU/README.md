# GPU (Linux 6.18, SpacemiT K3)

PowerVR Rogue driver for the integrated GPU, null display driver, changes to the mainline PowerVR driver,
and support for PCIe AMD GPUs.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-drm-ttm-allow-write-combined-mappings-on-risc-v.patch](0001-drm-ttm-allow-write-combined-mappings-on-risc-v.patch) | drm/ttm: allow write-combined mappings on RISC-V | 1 | 1 kB |
| [0002-drm-ttm-do-not-use-cached-mappings-for-non-coherent-devices.patch](0002-drm-ttm-do-not-use-cached-mappings-for-non-coherent-devices.patch) | drm/ttm: do not use cached mappings for non-coherent devices | 6 | 6 kB |
| [0003-drm-amdgpu-disable-dynamic-pcie-speed-switching-on-k3.patch](0003-drm-amdgpu-disable-dynamic-pcie-speed-switching-on-k3.patch) | drm/amdgpu: disable dynamic PCIe speed switching on K3 | 1 | 1 kB |
| [0004-drm-imagination-add-acpi-and-autosuspend-support.patch](0004-drm-imagination-add-acpi-and-autosuspend-support.patch) | drm/imagination: add ACPI and autosuspend support | 6 | 9 kB |
| [0005-drm-img-rogue-add-base-types-and-utilities.patch](0005-drm-img-rogue-add-base-types-and-utilities.patch) | drm/img-rogue: add base types and utilities | 40 | 0.6 MB |
| [0006-drm-img-rogue-add-hardware-definitions.patch](0006-drm-img-rogue-add-hardware-definitions.patch) | drm/img-rogue: add hardware definitions | 93 | 1.2 MB |
| [0007-drm-img-rogue-add-firmware-interface-definitions.patch](0007-drm-img-rogue-add-firmware-interface-definitions.patch) | drm/img-rogue: add firmware interface definitions | 13 | 0.4 MB |
| [0008-drm-img-rogue-add-os-abstraction-layer.patch](0008-drm-img-rogue-add-os-abstraction-layer.patch) | drm/img-rogue: add OS abstraction layer | 49 | 0.7 MB |
| [0009-drm-img-rogue-add-memory-management.patch](0009-drm-img-rogue-add-memory-management.patch) | drm/img-rogue: add memory management | 59 | 1.7 MB |
| [0010-drm-img-rogue-add-transport-layer-and-tracing.patch](0010-drm-img-rogue-add-transport-layer-and-tracing.patch) | drm/img-rogue: add transport layer and tracing | 24 | 0.4 MB |
| [0011-drm-img-rogue-add-synchronisation-primitives-and-fences.patch](0011-drm-img-rogue-add-synchronisation-primitives-and-fences.patch) | drm/img-rogue: add synchronisation primitives and fences | 38 | 0.5 MB |
| [0012-drm-img-rogue-add-device-independent-services.patch](0012-drm-img-rogue-add-device-independent-services.patch) | drm/img-rogue: add device independent services | 47 | 0.9 MB |
| [0013-drm-img-rogue-add-rgx-device-management.patch](0013-drm-img-rogue-add-rgx-device-management.patch) | drm/img-rogue: add RGX device management | 34 | 1.2 MB |
| [0014-drm-img-rogue-add-rgx-command-submission.patch](0014-drm-img-rogue-add-rgx-command-submission.patch) | drm/img-rogue: add RGX command submission | 21 | 0.7 MB |
| [0015-drm-img-rogue-add-rgx-debug-and-profiling.patch](0015-drm-img-rogue-add-rgx-debug-and-profiling.patch) | drm/img-rogue: add RGX debug and profiling | 27 | 0.7 MB |
| [0016-drm-img-rogue-add-user-space-bridge.patch](0016-drm-img-rogue-add-user-space-bridge.patch) | drm/img-rogue: add user space bridge | 70 | 1.1 MB |
| [0017-drm-img-rogue-add-devfreq-based-dvfs.patch](0017-drm-img-rogue-add-devfreq-based-dvfs.patch) | drm/img-rogue: add devfreq based DVFS | 5 | 67 kB |
| [0018-drm-img-rogue-add-drm-and-platform-driver-glue.patch](0018-drm-img-rogue-add-drm-and-platform-driver-glue.patch) | drm/img-rogue: add DRM and platform driver glue | 7 | 73 kB |
| [0019-drm-img-rogue-add-spacemit-k3-platform-support.patch](0019-drm-img-rogue-add-spacemit-k3-platform-support.patch) | drm/img-rogue: add SpacemiT K3 platform support | 6 | 38 kB |
| [0020-drm-img-rogue-hook-the-driver-into-kbuild.patch](0020-drm-img-rogue-hook-the-driver-into-kbuild.patch) | drm/img-rogue: hook the driver into Kbuild | 7 | 29 kB |
| [0021-drm-img-rogue-add-imagination-test-chip-platform-files.patch](0021-drm-img-rogue-add-imagination-test-chip-platform-files.patch) | drm/img-rogue: add Imagination test chip platform files | 48 | 1.4 MB |
| [0022-drm-nulldisp-add-powervr-null-display-driver.patch](0022-drm-nulldisp-add-powervr-null-display-driver.patch) | drm/nulldisp: add PowerVR null display driver | 20 | 0.2 MB |
| [0023-riscv-dts-spacemit-add-gpu-nodes-for-k3.patch](0023-riscv-dts-spacemit-add-gpu-nodes-for-k3.patch) | riscv: dts: spacemit: add GPU nodes for K3 | 1 | 2 kB |
| [0024-riscv-dts-spacemit-describe-gpu-on-k3-boards.patch](0024-riscv-dts-spacemit-describe-gpu-on-k3-boards.patch) | riscv: dts: spacemit: describe GPU on K3 boards | 8 | 6 kB |
| [0025-riscv-configs-enable-gpu-on-k3.patch](0025-riscv-configs-enable-gpu-on-k3.patch) | riscv: configs: enable GPU on K3 | 3 | 2 kB |

## Notes

- The `drm/img-rogue: add ...` patches before `hook the driver into Kbuild` only add files that are not built yet.
- Changes made by SpacemiT to generic driver files are part of the patches adding those files.
- The test chip platform files are never built and can be dropped.
- `originals-commits/` keeps the previous single patch of this subject, made for v6.18.3, with the list of the
  original SpacemiT commits. It is not in `series`.
