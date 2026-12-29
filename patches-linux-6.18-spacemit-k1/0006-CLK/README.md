# CLK (Linux 6.18, SpacemiT K1)

Clock controllers of the K1 and K1 Pro.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-dt-bindings-clock-add-spacemit-k1-clock-ids.patch](0001-dt-bindings-clock-add-spacemit-k1-clock-ids.patch) | dt-bindings: clock: add SpacemiT K1 clock IDs | 1 | 7 kB |
| [0002-dt-bindings-clock-add-spacemit-k1-pro-clock-ids.patch](0002-dt-bindings-clock-add-spacemit-k1-pro-clock-ids.patch) | dt-bindings: clock: add SpacemiT K1 Pro clock IDs | 1 | 4 kB |
| [0003-clk-spacemit-add-common-clock-types.patch](0003-clk-spacemit-add-common-clock-types.patch) | clk: spacemit: add common clock types | 10 | 58 kB |
| [0004-clk-spacemit-add-k1-clock-driver.patch](0004-clk-spacemit-add-k1-clock-driver.patch) | clk: spacemit: add K1 clock driver | 5 | 70 kB |
| [0005-clk-spacemit-add-k1-pro-clock-driver.patch](0005-clk-spacemit-add-k1-pro-clock-driver.patch) | clk: spacemit: add K1 Pro clock driver | 4 | 22 kB |
| [0006-clk-spacemit-hook-the-drivers-into-kbuild.patch](0006-clk-spacemit-hook-the-drivers-into-kbuild.patch) | clk: spacemit: hook the drivers into Kbuild | 3 | 2 kB |

## Notes

- Linux 6.18 has its own K1 clock driver, with files of the same name. The SpacemiT one was moved to
  `drivers/clk/spacemit/k1x/` so that both can be built.
