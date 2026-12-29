# DISPLAY (Linux 6.12, SpacemiT K3)

Display controller, MIPI DSI, DisplayPort and panel support.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-drm-probe-helper-default-to-1920x1080-without-edid.patch](0001-drm-probe-helper-default-to-1920x1080-without-edid.patch) | drm/probe-helper: default to 1920x1080 without EDID | 1 | 1 kB |
| [0002-drm-dp-allow-aux-controllers-without-zero-sized-transfers.patch](0002-drm-dp-allow-aux-controllers-without-zero-sized-transfers.patch) | drm/dp: allow AUX controllers without zero sized transfers | 2 | 3 kB |
| [0003-drm-spacemit-add-dpu-hardware-support.patch](0003-drm-spacemit-add-dpu-hardware-support.patch) | drm/spacemit: add DPU hardware support | 35 | 0.4 MB |
| [0004-drm-spacemit-add-mipi-dsi-and-d-phy-support.patch](0004-drm-spacemit-add-mipi-dsi-and-d-phy-support.patch) | drm/spacemit: add MIPI DSI and D-PHY support | 5 | 72 kB |
| [0005-drm-spacemit-add-sysfs-controls-and-hotplug-notifier.patch](0005-drm-spacemit-add-sysfs-controls-and-hotplug-notifier.patch) | drm/spacemit: add sysfs controls and hotplug notifier | 8 | 14 kB |
| [0006-drm-spacemit-add-backlight-driver.patch](0006-drm-spacemit-add-backlight-driver.patch) | drm/spacemit: add backlight driver | 4 | 7 kB |
| [0007-drm-spacemit-add-frame-buffer-compression-memory-tests.patch](0007-drm-spacemit-add-frame-buffer-compression-memory-tests.patch) | drm/spacemit: add frame buffer compression memory tests | 3 | 13 kB |
| [0008-drm-spacemit-add-k3-display-driver.patch](0008-drm-spacemit-add-k3-display-driver.patch) | drm/spacemit: add K3 display driver | 31 | 0.4 MB |
| [0009-riscv-dts-spacemit-add-display-nodes-for-k3.patch](0009-riscv-dts-spacemit-add-display-nodes-for-k3.patch) | riscv: dts: spacemit: add display nodes for K3 | 3 | 2 kB |
| [0010-riscv-dts-spacemit-describe-display-on-k3-boards.patch](0010-riscv-dts-spacemit-describe-display-on-k3-boards.patch) | riscv: dts: spacemit: describe display on K3 boards | 16 | 39 kB |
| [0011-riscv-configs-enable-display-on-k3.patch](0011-riscv-configs-enable-display-on-k3.patch) | riscv: configs: enable display on K3 | 3 | 2 kB |

## Notes

- The DisplayPort driver does not compile with `CONFIG_SND_SOC` disabled, which is why `AUDIO` comes first.
