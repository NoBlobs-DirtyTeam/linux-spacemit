# CAMERA (Linux 6.6, SpacemiT K1)

Camera sensors interface, ISP, post processor and virtual camera.

| Patch | Contents | Files | Size |
|---|---|--:|--:|
| [0001-media-uapi-add-spacemit-k1-camera-headers.patch](0001-media-uapi-add-spacemit-k1-camera-headers.patch) | media: uapi: add SpacemiT K1 camera headers | 7 | 24 kB |
| [0002-media-k1x-add-camera-common-code.patch](0002-media-k1x-add-camera-common-code.patch) | media: k1x: add camera common code | 2 | 6 kB |
| [0003-media-k1x-add-csi-receiver-ccic-driver.patch](0003-media-k1x-add-csi-receiver-ccic-driver.patch) | media: k1x: add CSI receiver (CCIC) driver | 11 | 0.2 MB |
| [0004-media-k1x-add-sensor-driver.patch](0004-media-k1x-add-sensor-driver.patch) | media: k1x: add sensor driver | 2 | 45 kB |
| [0005-media-k1x-add-isp-driver.patch](0005-media-k1x-add-isp-driver.patch) | media: k1x: add ISP driver | 8 | 0.2 MB |
| [0006-media-k1x-add-post-processor-cpp-driver.patch](0006-media-k1x-add-post-processor-cpp-driver.patch) | media: k1x: add post processor (CPP) driver | 12 | 0.1 MB |
| [0007-media-k1x-add-v4l2-front-end-and-hook-the-camera-into-kbuild.patch](0007-media-k1x-add-v4l2-front-end-and-hook-the-camera-into-kbuild.patch) | media: k1x: add V4L2 front end and hook the camera into Kbuild | 33 | 0.4 MB |
| [0008-dma-buf-heaps-share-buffers-with-the-virtual-camera.patch](0008-dma-buf-heaps-share-buffers-with-the-virtual-camera.patch) | dma-buf: heaps: share buffers with the virtual camera | 1 | 3 kB |
| [0009-media-spacemit-add-virtual-camera-driver.patch](0009-media-spacemit-add-virtual-camera-driver.patch) | media: spacemit: add virtual camera driver | 7 | 37 kB |
| [0010-riscv-dts-spacemit-describe-camera-on-k1-boards.patch](0010-riscv-dts-spacemit-describe-camera-on-k1-boards.patch) | riscv: dts: spacemit: describe camera on K1 boards | 23 | 46 kB |
| [0011-riscv-configs-enable-camera-on-k1.patch](0011-riscv-configs-enable-camera-on-k1.patch) | riscv: configs: enable camera on K1 | 5 | 4 kB |

## Notes

- `originals-commits/` keeps the previous single patch of this subject, made for v6.6.63, with the list of the
  original SpacemiT commits. It is not in `series`.
