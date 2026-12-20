# Tanzanite upstream commit review — 2026-12-20

## Scope

Reviewed recent public source changes for the Xiaomi Redmi Note 14 4G product family (codename `tanzanite`). This is source review only. It does not prove a build artifact is bootable on a particular handset or provide a supported bootloader-unlock/recovery route.

## Relevant upstream commits reviewed

- [Drop unused fastbootD `bypass_lock_state` Soong config](https://github.com/Tanzanite-Prjkt/android_device_xiaomi_tanzanite/commit/f8e58cbefa110227624c4fccfa135f516027c6d8). The commit removes one unused build configuration line. It is not a bootloader-unlock method, a FastbootD exploit, or evidence that a locked device can accept unsigned images.
- [Route USB audio through the primary HAL](https://github.com/Tanzanite-Prjkt/android_device_xiaomi_tanzanite/commit/9f844f12405034ca59d554e7ae2b844597bb2cb0). This is an OS audio-routing change and does not address boot loops or Recovery/MiAssistant detection.
- [Update the `fenrir` LK patch](https://github.com/Tanzanite-Prjkt/android_vendor_xiaomi_tanzanite-firmware/commit/7b20bc928798eeabcc78fced3de3380fb8718802). The commit changes a tracked `lk.img` firmware object reference. It is boot-chain-sensitive and is not a complete signed recovery package. Do not flash or substitute it without exact model/region/build matching and a validated recovery path.

The device tree is maintained on the [LineageOS 24.0 branch](https://github.com/Tanzanite-Prjkt/android_device_xiaomi_tanzanite/tree/lineage-24.0). Device-tree source and commit activity are useful development leads, but do not by themselves establish a ready-to-install ROM, signed package provenance, exact stock firmware compatibility, or a route around Xiaomi's locked-bootloader restrictions.

## Project impact

No reviewed commit resolves the current recovery/boot-loop problem or makes Fastboot/FastbootD commands available while USB enumeration is absent. These commits do not change the existing stop conditions: identify exact device/build, verify package provenance and hash, and require a documented recovery path before any write. Keep the reviewed commits as research references only.

## Next steps

1. Confirm exact model, region, and installed build from reliable local evidence when the phone is reachable.
2. Check the device tree and firmware history for explicit support matching that exact build and region.
3. Obtain a complete package with provenance and integrity metadata, then establish a vendor-supported or independently validated recovery path.
4. Keep all bootloader, partition, and firmware writes deferred until those checks pass.
