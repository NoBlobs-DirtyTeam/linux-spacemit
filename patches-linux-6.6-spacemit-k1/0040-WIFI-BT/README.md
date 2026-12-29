# WIFI-BT (Linux 6.6, SpacemiT K1)

Power sequencing of Wi-Fi and Bluetooth modules, and changes to mainline drivers.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-soc-spacemit-add-wi-fi-and-bluetooth-power-sequencing.patch](0001-soc-spacemit-add-wi-fi-and-bluetooth-power-sequencing.patch) | soc: spacemit: add Wi-Fi and Bluetooth power sequencing | 9 | 33 kB |
| [0002-wifi-rtw89-8852be-power-the-module-up-on-k1.patch](0002-wifi-rtw89-8852be-power-the-module-up-on-k1.patch) | wifi: rtw89: 8852be: power the module up on K1 | 1 | 1 kB |
| [0003-bluetooth-btrtl-handle-a-missing-register-read-reply.patch](0003-bluetooth-btrtl-handle-a-missing-register-read-reply.patch) | Bluetooth: btrtl: handle a missing register read reply | 1 | 1 kB |
| [0004-wifi-cfg80211-lower-the-regulatory-db-failure-message.patch](0004-wifi-cfg80211-lower-the-regulatory-db-failure-message.patch) | wifi: cfg80211: lower the regulatory.db failure message | 1 | 1 kB |
| [0005-riscv-dts-spacemit-describe-wi-fi-and-bluetooth-on-k1-boards.patch](0005-riscv-dts-spacemit-describe-wi-fi-and-bluetooth-on-k1-boards.patch) | riscv: dts: spacemit: describe Wi-Fi and Bluetooth on K1 boards | 20 | 23 kB |
| [0006-riscv-configs-enable-wi-fi-and-bluetooth-on-k1.patch](0006-riscv-configs-enable-wi-fi-and-bluetooth-on-k1.patch) | riscv: configs: enable Wi-Fi and Bluetooth on K1 | 4 | 2 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.6.63, with the list of the
  original SpacemiT commits. It is not in `series`.
