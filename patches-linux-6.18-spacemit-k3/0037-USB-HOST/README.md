# USB-HOST (Linux 6.18, SpacemiT K3)

USB hosts, dual role controllers and storage quirks.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-dt-bindings-usb-add-spacemit-dwc3.patch](0001-dt-bindings-usb-add-spacemit-dwc3.patch) | dt-bindings: usb: add SpacemiT DWC3 | 1 | 3 kB |
| [0002-usb-dwc3-adapt-to-spacemit-k3.patch](0002-usb-dwc3-adapt-to-spacemit-k3.patch) | usb: dwc3: adapt to SpacemiT K3 | 7 | 12 kB |
| [0003-usb-dwc3-generic-plat-support-spacemit-k1-and-k3.patch](0003-usb-dwc3-generic-plat-support-spacemit-k1-and-k3.patch) | usb: dwc3: generic-plat: support SpacemiT K1 and K3 | 1 | 7 kB |
| [0004-usb-host-xhci-adapt-to-spacemit-k3.patch](0004-usb-host-xhci-adapt-to-spacemit-k3.patch) | usb: host: xhci: adapt to SpacemiT K3 | 4 | 5 kB |
| [0005-usb-misc-onboard-dev-add-fe1-1-hub-and-rtl8852be.patch](0005-usb-misc-onboard-dev-add-fe1-1-hub-and-rtl8852be.patch) | usb: misc: onboard_dev: add FE1.1 hub and RTL8852BE | 2 | 4 kB |
| [0006-usb-storage-add-uas-fixes-and-quirks.patch](0006-usb-storage-add-uas-fixes-and-quirks.patch) | usb: storage: add UAS fixes and quirks | 2 | 2 kB |
| [0007-riscv-dts-spacemit-add-usb-nodes-for-k3.patch](0007-riscv-dts-spacemit-add-usb-nodes-for-k3.patch) | riscv: dts: spacemit: add USB nodes for K3 | 1 | 4 kB |
| [0008-riscv-dts-spacemit-describe-usb-on-k3-boards.patch](0008-riscv-dts-spacemit-describe-usb-on-k3-boards.patch) | riscv: dts: spacemit: describe USB on K3 boards | 19 | 22 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.18.3, with the list of the
  original SpacemiT commits. It is not in `series`.
