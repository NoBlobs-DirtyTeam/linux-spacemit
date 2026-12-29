# ETHERNET-REALTEK (Linux 6.18, SpacemiT K3)

Out-of-tree Realtek r8127 driver.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-r8169-leave-the-rtl8127-to-the-vendor-driver.patch](0001-r8169-leave-the-rtl8127-to-the-vendor-driver.patch) | r8169: leave the RTL8127 to the vendor driver | 1 | 1 kB |
| [0002-net-realtek-add-vendor-r8127-driver.patch](0002-net-realtek-add-vendor-r8127-driver.patch) | net: realtek: add vendor r8127 driver | 19 | 1.0 MB |
| [0003-riscv-configs-enable-realtek-pcie-ethernet-on-k3.patch](0003-riscv-configs-enable-realtek-pcie-ethernet-on-k3.patch) | riscv: configs: enable Realtek PCIe Ethernet on K3 | 3 | 2 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.18.3, with the list of the
  original SpacemiT commits. It is not in `series`.
