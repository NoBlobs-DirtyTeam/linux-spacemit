# WIFI-BT (Linux 6.18, SpacemiT K3)

Changes to mainline Wi-Fi and Bluetooth drivers.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-wifi-rtw89-pci-enable-36-bit-dma-on-k3-and-fix-resume.patch](0001-wifi-rtw89-pci-enable-36-bit-dma-on-k3-and-fix-resume.patch) | wifi: rtw89: pci: enable 36-bit DMA on K3 and fix resume | 1 | 1 kB |
| [0002-bluetooth-btusb-tolerate-a-busy-reset-gpio.patch](0002-bluetooth-btusb-tolerate-a-busy-reset-gpio.patch) | Bluetooth: btusb: tolerate a busy reset GPIO | 1 | 1 kB |
| [0003-bluetooth-hci-h5-support-the-rtl8852bs.patch](0003-bluetooth-hci-h5-support-the-rtl8852bs.patch) | Bluetooth: hci_h5: support the RTL8852BS | 1 | 7 kB |
| [0004-riscv-dts-spacemit-describe-wi-fi-and-bluetooth-on-k3-boards.patch](0004-riscv-dts-spacemit-describe-wi-fi-and-bluetooth-on-k3-boards.patch) | riscv: dts: spacemit: describe Wi-Fi and Bluetooth on K3 boards | 8 | 6 kB |

## Notes

- The `btrtl` NULL pointer fix of the SpacemiT tree is not here: v6.18.71 already has it.
- `originals-commits/` keeps the previous single patch of this subject, made for v6.18.3, with the list of the
  original SpacemiT commits. It is not in `series`.
