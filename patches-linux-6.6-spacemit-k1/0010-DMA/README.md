# DMA (Linux 6.6, SpacemiT K1)

DMA controllers and bounce buffers.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-dt-bindings-dma-add-spacemit-k1-request-lines.patch](0001-dt-bindings-dma-add-spacemit-k1-request-lines.patch) | dt-bindings: dma: add SpacemiT K1 request lines | 1 | 2 kB |
| [0002-swiotlb-use-larger-segments-on-k1.patch](0002-swiotlb-use-larger-segments-on-k1.patch) | swiotlb: use larger segments on K1 | 1 | 1 kB |
| [0003-dmaengine-dw-axi-dmac-support-more-than-16-handshakes.patch](0003-dmaengine-dw-axi-dmac-support-more-than-16-handshakes.patch) | dmaengine: dw-axi-dmac: support more than 16 handshakes | 2 | 5 kB |
| [0004-dmaengine-add-spacemit-k1-peripheral-dma-driver.patch](0004-dmaengine-add-spacemit-k1-peripheral-dma-driver.patch) | dmaengine: add SpacemiT K1 peripheral DMA driver | 3 | 47 kB |
| [0005-dmaengine-add-spacemit-audio-dma-driver.patch](0005-dmaengine-add-spacemit-audio-dma-driver.patch) | dmaengine: add SpacemiT audio DMA driver | 3 | 22 kB |
| [0006-dmaengine-add-user-space-dma-driver.patch](0006-dmaengine-add-user-space-dma-driver.patch) | dmaengine: add user space DMA driver | 3 | 11 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.6.63, with the list of the
  original SpacemiT commits. It is not in `series`.
