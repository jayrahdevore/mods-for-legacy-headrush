# Flashing from Linux

Confirmed working end-to-end on a real HeadRush MX5 (firmware 2.7): build
the mod and flash it, entirely on Linux, with no Windows/macOS machine and
no Wine. This was not previously possible — every other platform's
"flash" step means running the vendor's own unmodified
`FirmwareUpdater.exe`/`.app` (see [`BUILDING.md`](BUILDING.md)), and no
Linux build of that tool exists.

This works because the device's firmware-update mode speaks **genuine
Android fastboot over USB**. Linux has a mature, standard
fastboot tool (`fastboot`, from Android's `platform-tools` — on most
distros it's packaged as `android-tools`), so this never needed any new
USB protocol code in this repo, just a way to split `Update.img` into the
three raw images fastboot expects one at a time.

## One-time setup

Install `fastboot` (`android-tools` on most distros; on Nix, run
everything below inside `nix-shell -p android-tools` if you don't want it
installed permanently). You'll also need USB permission to open the
device as a non-root user — most distros' `android-tools`/`adb` packages
ship a udev rule for this already; if `fastboot devices` below shows
nothing while `lsusb` sees the device, that's the first thing to check.

## Procedure

1. **Build the patched image** (same as any other platform —
   see [`BUILDING.md`](BUILDING.md)):

   ```sh
   build/gui-core-cli stock_Update.img Update_nam.img --model mx5 --instances 2
   ```

2. **Split it into fastboot-flashable sub-images** with this repo's
   `fit-extract-cli` (new — wraps `core/fit_image.c`/`core/xz_codec.c` to
   undo the FIT container and xz compression `Update.img` wraps each
   sub-image in):

   ```sh
   mkdir -p flash_out
   build/fit-extract-cli Update_nam.img flash_out
   # writes flash_out/{splash,recoverysplash,rootfs}.img
   ```

3. **Put the device in firmware-update mode**: on the touchscreen, go to
   **Global Settings → "…" (more actions) → Firmware Update**. This is
   *not* the footswitch-hold recovery combo — that's a separate,
   post-brick-only path (see [`RECOVERY.md`](RECOVERY.md)). Connect it to
   your Linux machine via USB.

4. **Confirm it's visible to fastboot**:

   ```sh
   fastboot devices -l
   # A12301251620363        Android Fastboot usb:3-3
   ```

5. **Unlock write access.** The device's fastboot build rejects
   `flash`/`erase` with `permission denied` until this OEM command runs
   once per power cycle:

   ```sh
   fastboot oem inmusic-unlock-magic-7de5fbc22b8c524e
   ```

   This string was recovered from `FirmwareUpdater.exe`'s own strings — it
   is not documented by inMusic/HeadRush anywhere. It unlocks *fastboot
   write access for the current session*; nothing about the unlock itself
   has shown any destructive or persistent side effect across the
   real-hardware test this doc is based on.

6. **Flash each partition** (same three names as the FIT sub-images):

   ```sh
   fastboot flash splash flash_out/splash.img
   fastboot flash recoverysplash flash_out/recoverysplash.img
   fastboot flash rootfs flash_out/rootfs.img
   ```

7. **Reboot**:

   ```sh
   fastboot reboot
   ```

Confirmed on real hardware: device boots normally, Anxiety OD's NAM hijack
works exactly as it does after a Windows/macOS flash.

## If something goes wrong

Same recovery path as any other platform — see
[`RECOVERY.md`](RECOVERY.md). Keep the original, unmodified stock
`Update.img` around; if you need to recover, you can flash it back with
this exact same `fit-extract-cli` + `fastboot flash` procedure, just
pointed at the unpatched image.

## Open questions / not yet done

- The real vendor `FirmwareUpdater.exe` may do more than three flashes
  (e.g. a `getvar`-based pre-flight check, or a different unlock
  mechanism in some firmware/model combination) — this procedure is
  derived from what worked on one real MX5 on firmware 2.7, not from
  reading the vendor tool's actual control flow byte-for-byte.
- Pedalboard/Gigboard haven't been tested this way yet — the fastboot
  transport and partition names are expected to be identical (same board
  family, same `Update.img` shape), but unconfirmed.
- Whether the `inmusic-unlock-magic` unlock has any side effect beyond
  lifting the write permission for the current USB session (e.g. a
  persistent flag, a `data` wipe) hasn't been exhaustively tested beyond
  the one successful run this doc documents.
