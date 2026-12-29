# PINCTRL-GPIO (Linux 7.3, SpacemiT K1)

Pin controllers and GPIO.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-dt-bindings-pinctrl-add-spacemit-k1-definitions.patch](0001-dt-bindings-pinctrl-add-spacemit-k1-definitions.patch) | dt-bindings: pinctrl: add SpacemiT K1 definitions | 2 | 10 kB |
| [0002-pinctrl-single-support-k1-edge-wakeup-and-pin-sleep-states.patch](0002-pinctrl-single-support-k1-edge-wakeup-and-pin-sleep-states.patch) | pinctrl: single: support K1 edge wakeup and pin sleep states | 1 | 18 kB |
| [0003-pinctrl-spacemit-add-k1-pro-pin-controller-driver.patch](0003-pinctrl-spacemit-add-k1-pro-pin-controller-driver.patch) | pinctrl: spacemit: add K1 Pro pin controller driver | 5 | 24 kB |
| [0004-gpio-add-spacemit-k1-gpio-driver.patch](0004-gpio-add-spacemit-k1-gpio-driver.patch) | gpio: add SpacemiT K1 GPIO driver | 4 | 14 kB |

## Notes

- Linux 7.3 removed `of_get_named_gpio()`. The GPIO patch adds `include/soc/spacemit/of_gpio.h`, which gives it back to
  the SpacemiT drivers.
