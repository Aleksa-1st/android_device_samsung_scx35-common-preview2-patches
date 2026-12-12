# android_device_samsung_scx35-common for SM-T560 Preview 2

This repository supplies the changes to device/samsung/scx35-common for LineageOS 19.1 on the Wi-Fi Samsung Galaxy Tab E SM-T560. Adapt common SCX35 boot/DT construction, power and touch HALs, media configs, init, USB and SELinux policy.

The pinned upstream revision is 7c27b2842615e0edda6dd615ad44011f7a8cd216. Its authorship, history and licenses remain in the upstream repository. [Upstream source](https://github.com/gtel3g/android_device_samsung_scx35-common).

The upstream tree contains libstlport/libstlport.so, whose redistribution terms for that compiled copy remain unverified. The upstream checkout is acquired separately by the pinned manifest.

From a fresh pinned checkout, the manifest project’s apply-overlays.py checks the base and applies preview2.patch. The recorded source tree is 9fa18b6bdeeb1bbe19ae37e1bc21b24e0f9f20fc. Follow the manifest’s host tools, vendor inputs, GCC 4.8 and build instructions. [Pinned build instructions](https://github.com/NikeDudeeGAMER/android_manifest_gtelwifi_preview2).

The patch targets the released Android 12L port. A fresh source build and a clean flash of this revision remain unverified. [Published Preview 2](https://github.com/NikeDudeeGAMER/lineage-19.1-gtelwifi/releases/tag/preview-2).
