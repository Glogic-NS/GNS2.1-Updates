# GLOGIC Smart Gauge: firmware

Firmware for the GLOGIC Smart Gauge (GNS2.1).

- **Update over Wi-Fi (normal way):** on the gauge, Settings › Software
  Update. The gauge installs the latest release from this page, only if it
  carries the GLOGIC signature.
- **Install or repair over USB:** https://glogic-ns.github.io/GNS2.1-Updates/
  (Chrome or Edge on a computer, USB-C data cable). Settings are kept.

Releases are published by GLOGIC; each one holds `manifest.json`,
`firmware.sig`, `firmware.bin` (Wi-Fi updates) and `bootloader.bin`,
`partitions.bin`, `boot_app0.bin` (USB installs).
