<!-- SPDX-License-Identifier: GPL-2.0-only -->
<!-- Copyright (C) 2026 Thalles Campagnani -->

# SpacemiT Linux patches, organized by subject

SpacemiT publishes the kernels for its RISC-V SoCs as forks of Linux with thousands of commits of all
kinds mixed together. This repository turns those forks into patches **organized by subject** (GPU, VPU,
display, PCIe, ...), each one a logical series similar to a kernel submission.

The goal is to make it easy to see what SpacemiT changed, subject by subject, and to tell the SoC support
apart from third-party drivers and binary blobs. The patches are not meant to be submitted as they are.

> **Dirty team repository.** It contains SpacemiT code, third-party vendor drivers and binary firmware.
> If you work on a clean-room reimplementation of any of it, such as the free firmware of the
> [NoBlobs](https://github.com/NoBlobs) project, do not read this repository.

| Patches | SoC | Applies to | Origin | Folders | Patches |
|---|---|---|---|--:|--:|
| [`patches-linux-6.6-spacemit-k1`](patches-linux-6.6-spacemit-k1/README.md) | K1 | v6.6.166 | SpacemiT 6.6, branch `k1-bl-v2.2.y` | 58 | 339 |
| [`patches-linux-6.12-spacemit-k1`](patches-linux-6.12-spacemit-k1/README.md) | K1 | v6.12.123 | Port of the 6.6 set | 56 | 330 |
| [`patches-linux-6.18-spacemit-k1`](patches-linux-6.18-spacemit-k1/README.md) | K1 | v6.18.71 | Port of the 6.6 set | 56 | 328 |
| [`patches-linux-7.3-spacemit-k1`](patches-linux-7.3-spacemit-k1/README.md) | K1 | v7.3.11 | Port of the 6.6 set | 56 | 326 |
| [`patches-linux-6.12-spacemit-k3`](patches-linux-6.12-spacemit-k3/README.md) | K3 | v6.12.123 | Port of the 6.18 set | 58 | 286 |
| [`patches-linux-6.18-spacemit-k3`](patches-linux-6.18-spacemit-k3/README.md) | K3 | v6.18.71 | SpacemiT 6.18, branch `k3-br-v1.0.y` | 59 | 286 |
| [`patches-linux-7.3-spacemit-k3`](patches-linux-7.3-spacemit-k3/README.md) | K3 | v7.3.11 | Port of the 6.18 set | 58 | 273 |

SpacemiT started from v6.6.63 (K1) and v6.18.3 (K3). All sets were moved to other releases, so none is an exact
copy of a SpacemiT tree. The original trees are in the SpacemiT submodules.

**All seven sets compile, but none was tested on hardware.**

## Layout

| Path | Contents |
|---|---|
| `patches-linux-*/` | The patches, one folder per subject, and the `series` file with their order |
| `linux-6.6/`, `linux-6.12/`, `linux-6.18/`, `linux-7.3/` | Submodules: original Linux, at the releases above |
| `linux-6.6-spacemit-k1/`, `linux-6.18-spacemit-k3/` | Submodules: SpacemiT forks |

Inside a patch set, every folder has a `README.md` with its index. In `patches-linux-6.6-spacemit-k1` and
`patches-linux-6.18-spacemit-k3` it also has an `originals-commits/` folder with the single patch the subject was made
from, which lists the original SpacemiT commits.

## Getting the sources

The patches can be read without the submodules. Each submodule is a full kernel history of a few gigabytes,
so fetch only what you need, for example:

```bash
git submodule update --init linux-6.6
```

## Applying the patches

For the K1 on Linux 6.6, from the root of this repository:

```bash
git -C linux-6.6 switch -c spacemit v6.6.166
```

```bash
while read -r p; do git -C linux-6.6 apply --index --whitespace=nowarn "$PWD/patches-linux-6.6-spacemit-k1/$p" || break; done < patches-linux-6.6-spacemit-k1/series
```

The README of every other set has the commands for it. Apply only one set to a kernel.

The README of each patch set has more details, including what was compiled and the known build problems.

## Warnings

- **Binary blobs.** The patches keep everything SpacemiT ships. That includes firmware embedded in some
  Wi-Fi and touchscreen drivers and, for the K3, a prebuilt root file system (`ROOTFS-BLOB`, for example
  [here](patches-linux-6.18-spacemit-k3/0059-ROOTFS-BLOB/README.md)). No complete audit was made.
- **Published private key.** The `FIT-SIGNING-KEYS` folder of the K3 sets
  ([here](patches-linux-6.18-spacemit-k3/0008-FIT-SIGNING-KEYS/README.md)) contains a private RSA key that SpacemiT made public. Never use it for secure boot.
- **Not tested on hardware.** The sets were only compiled. Drivers that no built configuration enables were not even
  compiled; the README of each set names the known ones.

This is not an official SpacemiT project.

## License

Like Linux itself, this repository is distributed under the GNU General Public License, version 2 only
(`GPL-2.0-only`), see [LICENSE](LICENSE). Kernel user space headers keep the `Linux-syscall-note` exception.

The code in the patches belongs to its respective authors, and the notices in each file prevail. Some files
are also available under other licenses, such as MIT or BSD. Embedded firmware and other binaries may be
covered by different terms and may come without source code.
