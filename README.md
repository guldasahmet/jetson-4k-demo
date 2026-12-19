# Jetson AGX Orin • Native 4K video processing

Jetson AGX Orin sustained 30 FPS at 3840 × 2160 while streaming processed video to a browser over WebRTC.

![Frame from the WebRTC recording with application counters](docs/assets/playback.jpg)

*The application processes 4K frames. The screen recording is 1080p and the preview has been resized for the web.*

## Streaming benchmarks

| Environment | Processing rate | Dropped frames | Mean power across monitored rails |
| --- | ---: | ---: | ---: |
| JetPack 6.2 | 30 FPS | 0 | 27.27 W |
| JetPack 7.2.2 | 30 FPS | 0 | 28.59 W |

Each run lasted two minutes with WebRTC streaming enabled. Power figures represent the time average of the combined readings from three monitored rails. They exclude the memory supply (VDDQ). The on-screen counter shows an instantaneous reading.

The frame rate measures on-device throughput. The test did not measure camera-to-browser latency.

---

[Ahmet Güldaş](https://github.com/guldasahmet) · Spikedge internship, 2026. This case study includes demonstration images and observations. The source code and internal design remain private.
