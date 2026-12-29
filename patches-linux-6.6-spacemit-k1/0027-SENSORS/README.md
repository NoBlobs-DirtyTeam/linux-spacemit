# SENSORS (Linux 6.6, SpacemiT K1)

ADC, light and motion sensors.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-iio-adc-add-spacemit-k1-driver.patch](0001-iio-adc-add-spacemit-k1-driver.patch) | iio: adc: add SpacemiT K1 driver | 3 | 8 kB |
| [0002-iio-light-stk3310-support-the-muse-paper-mini-sensor.patch](0002-iio-light-stk3310-support-the-muse-paper-mini-sensor.patch) | iio: light: stk3310: support the MUSE Paper mini sensor | 1 | 1 kB |
| [0003-misc-add-icm42607-motion-sensor-driver.patch](0003-misc-add-icm42607-motion-sensor-driver.patch) | misc: add ICM42607 motion sensor driver | 6 | 31 kB |
| [0004-riscv-dts-spacemit-describe-sensors-on-k1-boards.patch](0004-riscv-dts-spacemit-describe-sensors-on-k1-boards.patch) | riscv: dts: spacemit: describe sensors on K1 boards | 20 | 11 kB |
| [0005-riscv-configs-enable-sensors-on-k1.patch](0005-riscv-configs-enable-sensors-on-k1.patch) | riscv: configs: enable sensors on K1 | 4 | 2 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.6.63, with the list of the
  original SpacemiT commits. It is not in `series`.
