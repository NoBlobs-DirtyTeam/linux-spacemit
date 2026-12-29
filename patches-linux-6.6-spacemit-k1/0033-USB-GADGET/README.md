# USB-GADGET (Linux 6.6, SpacemiT K1)

USB device controller and gadget functions.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-usb-gadget-udc-add-spacemit-k1-driver.patch](0001-usb-gadget-udc-add-spacemit-k1-driver.patch) | usb: gadget: udc: add SpacemiT K1 driver | 4 | 93 kB |
| [0002-scsi-target-add-more-task-management-codes.patch](0002-scsi-target-add-more-task-management-codes.patch) | scsi: target: add more task management codes | 2 | 2 kB |
| [0003-scsi-target-allocate-scatterlists-below-4-gb-on-k1.patch](0003-scsi-target-allocate-scatterlists-below-4-gb-on-k1.patch) | scsi: target: allocate scatterlists below 4 GB on K1 | 2 | 1 kB |
| [0004-usb-gadget-f-tcm-support-multiple-commands.patch](0004-usb-gadget-f-tcm-support-multiple-commands.patch) | usb: gadget: f_tcm: support multiple commands | 2 | 33 kB |
| [0005-usb-gadget-f-ncm-work-around-hosts-without-zlp-support.patch](0005-usb-gadget-f-ncm-work-around-hosts-without-zlp-support.patch) | usb: gadget: f_ncm: work around hosts without ZLP support | 1 | 4 kB |
| [0006-usb-gadget-allocate-mass-storage-and-uvc-buffers-below-4-gb.patch](0006-usb-gadget-allocate-mass-storage-and-uvc-buffers-below-4-gb.patch) | usb: gadget: allocate mass storage and UVC buffers below 4 GB | 3 | 3 kB |
| [0007-riscv-dts-spacemit-add-usb-gadget-nodes-for-k1.patch](0007-riscv-dts-spacemit-add-usb-gadget-nodes-for-k1.patch) | riscv: dts: spacemit: add USB gadget nodes for K1 | 1 | 2 kB |
| [0008-riscv-dts-spacemit-describe-usb-gadget-on-k1-boards.patch](0008-riscv-dts-spacemit-describe-usb-gadget-on-k1-boards.patch) | riscv: dts: spacemit: describe USB gadget on K1 boards | 26 | 22 kB |
| [0009-riscv-configs-enable-usb-gadget-on-k1.patch](0009-riscv-configs-enable-usb-gadget-on-k1.patch) | riscv: configs: enable USB gadget on K1 | 6 | 3 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.6.63, with the list of the
  original SpacemiT commits. It is not in `series`.
