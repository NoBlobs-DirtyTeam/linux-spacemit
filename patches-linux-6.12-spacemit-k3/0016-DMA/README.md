# DMA (Linux 6.12, SpacemiT K3)

DMA controllers.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-dt-bindings-dma-add-spacemit-k3-request-lines.patch](0001-dt-bindings-dma-add-spacemit-k3-request-lines.patch) | dt-bindings: dma: add SpacemiT K3 request lines | 1 | 3 kB |
| [0002-dmaengine-mmp-pdma-support-k3.patch](0002-dmaengine-mmp-pdma-support-k3.patch) | dmaengine: mmp_pdma: support K3 | 1 | 26 kB |
| [0003-dmaengine-add-spacemit-peripheral-dma-driver.patch](0003-dmaengine-add-spacemit-peripheral-dma-driver.patch) | dmaengine: add SpacemiT peripheral DMA driver | 3 | 46 kB |
| [0004-dmaengine-add-spacemit-audio-dma-driver.patch](0004-dmaengine-add-spacemit-audio-dma-driver.patch) | dmaengine: add SpacemiT audio DMA driver | 3 | 32 kB |
| [0005-dmaengine-add-spacemit-ai-dma-driver.patch](0005-dmaengine-add-spacemit-ai-dma-driver.patch) | dmaengine: add SpacemiT AI DMA driver | 5 | 32 kB |
| [0006-dmaengine-add-user-space-dma-driver.patch](0006-dmaengine-add-user-space-dma-driver.patch) | dmaengine: add user space DMA driver | 3 | 13 kB |

## Notes

- `mmp_pdma.c` is the version of Linux 6.18 with the SpacemiT changes.
