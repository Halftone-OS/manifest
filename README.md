# Halftone OS

Android 17, built on Qualcomm's CodeLinaro (CLO) release.

| File | Contents |
| --- | --- |
| `system.xml` | the CLO release `LA.QSSI.17.0.r1-13600-qssi.0`, unmodified |
| `halftone.xml` | what we remove, replace or add |
| `devices/` | one file per device, synced only when asked for |

## Sync

```
repo init -u https://github.com/Halftone-OS/manifest -b seventeen --depth=1 -g default,metroid
repo sync -c --no-tags -j8
```

Leave out `metroid` to sync without any device. The Nothing Phone (3) also
needs files from your own stock dump, see
[its device tree](https://github.com/Vints-Does-Metroid/msm-Metroid-device).

## Status

Early bring-up. Not built or booted yet.
