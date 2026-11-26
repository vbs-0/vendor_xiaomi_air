# vendor_xiaomi_air

Proprietary vendor blobs for the **Xiaomi Redmi 13C 5G / POCO M6 5G** (codename `air`, MediaTek Dimensity 6100+ / MT6835), packaged for an Android ROM build.

Clone it to `vendor/xiaomi/air` next to [`device_xiaomi_air`](https://github.com/vbs-0/device_xiaomi_air):

```sh
git clone https://github.com/vbs-0/vendor_xiaomi_air vendor/xiaomi/air
```

`device_xiaomi_air/device.mk` inherits it with:

```make
$(call inherit-product, vendor/xiaomi/air/air-vendor.mk)
```

## What is inside

| Path | Files | Size | What |
|---|---|---|---|
| `vendor/lib64/` | 484 | 454 MB | 64-bit HALs and libraries |
| `vendor/lib/` | 424 | 196 MB | 32-bit HALs and libraries |
| `vendor/bin/` | 161 | 21 MB | vendor daemons and tools |
| `vendor/etc/` | 453 | 5.0 MB | configuration, media codecs, permissions |
| `vendor/firmware/` | 29 | 901 KB | firmware images |
| `vendor/app/`, `vendor/priv-app/` | 6 | 76 KB | prebuilt vendor apps (network/tethering overlays) |

Total roughly 900 MB.

## How it is wired in

`air-vendor.mk` copies the trees into the image:

```make
PRODUCT_COPY_FILES += \
    $(call find-copy-subdir-files,*,$(LOCAL_PATH)/vendor/bin,$(TARGET_COPY_OUT_VENDOR)/bin) \
    $(call find-copy-subdir-files,*,$(LOCAL_PATH)/vendor/lib,$(TARGET_COPY_OUT_VENDOR)/lib) \
    $(call find-copy-subdir-files,*,$(LOCAL_PATH)/vendor/lib64,$(TARGET_COPY_OUT_VENDOR)/lib64) \
    $(call find-copy-subdir-files,*,$(LOCAL_PATH)/vendor/firmware,$(TARGET_COPY_OUT_VENDOR)/firmware)

PRODUCT_COPY_FILES += \
    $(call find-copy-subdir-files,*,$(LOCAL_PATH)/system,$(TARGET_COPY_OUT_SYSTEM))
```

Init scripts that clash with Soong modules are deliberately left out of the copy list.

## Re-extracting the blobs

Do not edit these files by hand. Pull them again from a stock ROM dump with the scripts in the device tree:

- `extract-files.sh` (Linux/macOS) — the usual LineageOS-style extractor
- `extract_blobs.ps1` and `generate_blob_list.ps1` (Windows PowerShell)

They read `proprietary-files.txt` and repopulate `proprietary/`.

## Notes

- Everything here is **proprietary Xiaomi/MediaTek code**, redistributed as-is for ROM building. It is not covered by the Apache-2.0 licence that applies to the device tree.
- The blobs match one stock firmware version. Mixing blobs from a different build is the usual cause of a ROM that boots but has no camera, modem or Wi-Fi.
