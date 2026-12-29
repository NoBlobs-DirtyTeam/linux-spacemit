# RISCV-VSTORE-ERRATUM (Linux 6.18, SpacemiT K3)

Workaround for the K3 vector store erratum.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-riscv-add-the-k3-vector-store-erratum-option-and-helpers.patch](0001-riscv-add-the-k3-vector-store-erratum-option-and-helpers.patch) | riscv: add the K3 vector store erratum option and helpers | 3 | 7 kB |
| [0002-riscv-xor-uaccess-avoid-partial-vector-stores-on-k3.patch](0002-riscv-xor-uaccess-avoid-partial-vector-stores-on-k3.patch) | riscv: xor, uaccess: avoid partial vector stores on K3 | 3 | 6 kB |
| [0003-crypto-riscv-add-k3-safe-aes-ghash-sm3-and-sm4-helpers.patch](0003-crypto-riscv-add-k3-safe-aes-ghash-sm3-and-sm4-helpers.patch) | crypto: riscv: add K3-safe AES, GHASH, SM3 and SM4 helpers | 7 | 48 kB |
| [0004-lib-crypto-riscv-avoid-indexed-stores-in-sha-2.patch](0004-lib-crypto-riscv-avoid-indexed-stores-in-sha-2.patch) | lib/crypto: riscv: avoid indexed stores in SHA-2 | 2 | 3 kB |
| [0005-lib-raid6-riscv-follow-vsetvli-and-disable-recovery-on-k3.patch](0005-lib-raid6-riscv-follow-vsetvli-and-disable-recovery-on-k3.patch) | lib/raid6: riscv: follow vsetvli and disable recovery on K3 | 2 | 32 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.18.3, with the list of the
  original SpacemiT commits. It is not in `series`.
