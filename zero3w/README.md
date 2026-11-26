# Radxa ZERO 3W

## Resources

- Loader: `rk356x_spl_loader_ddr1056_v1.12.109_no_check_todly.bin`, from [Radxa](https://dl.radxa.com/rock3/images/loader/rk356x_spl_loader_ddr1056_v1.12.109_no_check_todly.bin).
- OS: `Armbian_26.8.1_Radxa-zero3_trixie_vendor_6.1.115_minimal.img.xz` — Debian 13, vendor kernel 6.1.115, Minimal CLI (no desktop). Selected from the stable recommended images on the [Armbian ZERO 3 page](https://armbian.com/boards/radxa-zero3).
- [Pinned image mirror](https://armbian.chi.auroradev.org/dl/radxa-zero3/archive/Armbian_26.8.1_Radxa-zero3_trixie_vendor_6.1.115_minimal.img.xz) and [upstream SHA-256 file](https://armbian.chi.auroradev.org/dl/radxa-zero3/archive/Armbian_26.8.1_Radxa-zero3_trixie_vendor_6.1.115_minimal.img.xz.sha).
- [Radxa rkdeveloptool instructions](https://docs.radxa.com/en/zero/zero3/low-level-dev/rkdeveloptool).

## Flash eMMC

Flashing overwrites the target storage. Connect only the intended Rockchip board and remove its microSD card so the intended storage is unambiguous. Enter Maskrom mode using the board's boot button and USB data connection.

Run from this directory. `rkdeveloptool` must have USB read/write access (use sudo if needed).

```sh
sha256sum -c Armbian_26.8.1_Radxa-zero3_trixie_vendor_6.1.115_minimal.img.xz.sha
xz -dk Armbian_26.8.1_Radxa-zero3_trixie_vendor_6.1.115_minimal.img.xz
rkdeveloptool ld
rkdeveloptool db rk356x_spl_loader_ddr1056_v1.12.109_no_check_todly.bin
rkdeveloptool rfi
rkdeveloptool wl 0 Armbian_26.8.1_Radxa-zero3_trixie_vendor_6.1.115_minimal.img
rkdeveloptool rd
```

Do not pass the compressed `.xz` file to the flash command. Check that the reported flash capacity fits the extracted image before writing. A successful write/reset is not by itself proof that Linux has booted.

## Session status

2026-11-26:

- Downloaded and SHA-256-verified the compressed Armbian image; extracted size: 2,332,033,024 bytes.
- Transferred the requested loader successfully to the single connected Rockchip device (`2207:350a`, USB location 305).
- Storage query reported 29.8 GB Samsung flash.
- Wrote the raw image at LBA 0 with `rkdeveloptool wl`; completed at 100% with exit status 0.
- Read back the image-sized region. The first 32 MiB matched exactly; subsequent reads returned `0xCC` filler, including an independent read starting at 32 MiB. Full-image verification is therefore **not established**. This is consistent with the [32 MiB read-limit definition in Rockchip's source](https://github.com/rockchip-linux/u-boot/blob/next-dev/include/usb/rockusb.h).
- Raw image SHA-256: `a78367cc5d099872cfc0664c0e18215ce4538931205a35b4cfef960220bb0dc8`.
- No boot output was captured during a 25-second serial observation at 1,500,000 baud; Linux boot is not confirmed.
- The board disappeared from Rockchip USB mode before reset. A subsequent `rkdeveloptool rd` attempt found no device; no successful software reset is claimed.

USB access required a per-device ACL because this running session retained its old supplementary groups. The loader re-enumerates the USB device, so the ACL must apply to the new USB device node as well. Group membership changes take effect in a new login session.

The loader hash in `loader.sha256` is locally recorded for reproducibility, not an upstream authenticity signature. Verify it from the repository root with `sha256sum -c zero3w/loader.sha256`.
