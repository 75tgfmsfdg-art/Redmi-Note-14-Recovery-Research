# Redmi Note 14 4G: Safe Recovery Research

**Status:** In progress; device recovery path unresolved.

## Purpose

Provide an auditable process for diagnosing and recovering a boot-looping Redmi Note 14 4G. The project evidence indicates product family tanzanite, locked secure bootloader, and uncertainty about installed build and service eligibility. No erase, unlock, or firmware write is part of the verified work. Vendor-authorized diagnosis/recovery is preferred when self-service compatibility cannot be proven.

## Supported platforms and limits

Windows is documented for Platform-Tools and device-driver checks. Linux and macOS also run Platform-Tools but use platform-specific driver/package checks. Xiaomi account and service requirements vary by region and can change.

## Reproducible workflow

Identify exact model, sales region, codename, bootloader state, active slot, and build using read-only tools. Keep logs local and redact serial/IMEI. Verify region-matched package and digest. Confirm exact recovery method and supported device state. Back up accessible data. Stop if identity, package, or restore route is uncertain; use authorized service. Verify boot, network, and owner access after recovery.

## Privacy and safety

Keep device identifiers, personal reports, credentials, recovery keys, account data, and private network details local. Never upload raw audit output. Verify exact model, version, provenance, hashes/signatures, backup, and rollback before any device write. A guide, forum post, model response, or downloaded script is not authorization or proof of compatibility. This repository contains no firmware, ROM, installer image, personal audit data, or bypass instructions.

## Sources

- [Android Platform-Tools](https://developer.android.com/tools/releases/platform-tools).
- [Xiaomi official support](https://www.mi.com/global/support/) (regional recovery and service guidance).
- [Xiaomi bootloader safety guidance](https://www.mi.com/uk/support/faq/details/KA-533394/) (verify current regional applicability).
- [Android Verified Boot](https://source.android.com/docs/security/features/verifiedboot).
- [Tanzanite upstream commit review (2026-12-20)](docs/UPSTREAM-TANZANITE-REVIEW-2026-12-20.md) records recent device-tree and firmware changes. The reviewed commits are research references only and do not establish a recovery or unlock route.
- Reddit and XDA are community discovery sources only; validate instructions and artifacts against exact-device evidence.

## License

Original documentation is MIT licensed. Third-party projects and trademarks retain their own licenses.

## Project updates

Routine verified updates follow the [shared project publishing and improvement policy](https://github.com/75tgfmsfdg-art/Persona-Independent-AI/blob/main/docs/PROJECT-PUBLISHING-POLICY.md).
