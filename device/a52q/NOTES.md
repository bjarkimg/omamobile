<!-- SPDX-License-Identifier: MIT -->
# Samsung Galaxy A52 4G (`a52q`, `SM-A525F/DS`) Bring-Up Notes

Newest first. All `[V]` entries were observed on real `SM-A525F/DS` (`a52qnseea`, stock Android 14 / One UI 6 bootloader) hardware running mainline kernel `6.14.7-sm7125+` (`sm7125-mainline/linux` tag `sm7125-6.14.7-r2`) and Arch Linux ARM (`aarch64`).

---

## 2026-12-15 — Initial Mainline Boot, 90 Hz OLED + Adreno 618, Wi-Fi, Bluetooth, and Full UFS Root

### 1. Boot Chain (U-Boot UEFI + `systemd-boot`) `[V]`

- **Secondary U-Boot (`sm7125-mainline/u-boot`, branch `next`):** Built with `qcom_defconfig qcom-phone.config` and `DEVICE_TREE=qcom/sm7125-samsung-a52q`, gzipped `u-boot-nodtb.bin` + concatenated `sm7125-samsung-a52q.dtb`, packed via `mkbootimg --base 0x0 --kernel_offset 0x00008000 --pagesize 4096`.
- **Required Samsung partitions via Heimdall (`v2.2.2`):**
  - `VBMETA`: AVB-disabled `vbmeta.img` (`flags=3`, 8192 B, tested with LineageOS `a52q` `vbmeta.img`).
  - `DTBO`: `emptyDTBO.img` — exact size `25,165,824` bytes (`6144` × `4096` B sectors matching `a52q` PIT `DTBO` block count `6144`). Required to clear stock Samsung DTBO overlays that otherwise break mainline boot.
  - `BOOT`: `u-boot-a52q.img` (`663,552` B).
- **Booting Linux from `userdata`:**
  - U-Boot detects Samsung UFS (`scsi 0`, 118.5 GB, `4096`-byte logical sectors) and creates `blkmap 0` over `userdata` (`sda31`, 106.5 GB).
  - U-Boot's `fastboot` targets `mmc`, not `scsi` (UFS), so writing `userdata` is done via U-Boot's built-in **USB Mass Storage** menu item (`ums 0 scsi 0`), which exposes UFS directly over USB at 4096-byte sectors.
  - `systemd-boot` (`BOOTAA64.EFI`) **requires the uncompressed PE-COFF EFI-stub `Image`** (`CONFIG_EFI_STUB=y`); `Image.gz` fails with `Not a PE-COFF file`.
  - Because `userdata` holds a nested 4096-byte-sector GPT disk (`OMARCHY_EFI` FAT32 + `OMARCHY_ROOT` ext4), the initramfs needs a hook (`losetup -Pf --direct-io=on --sector-size 4096` on `/dev/disk/by-partlabel/userdata`) before root mount.
  - Expanding partition 2 online with `sfdisk -N 2 /dev/loop0` + `partx -u /dev/loop0` + `resize2fs /dev/loop0p2` cleanly grows `/` to `105 GiB` (`97 GiB` free).

### 2. Firmware Loading (`msm-firmware-loader` + `make-dynpart-mappings`) `[V]`

- `msm-firmware-loader` `1.10.0` (with `make-dynpart-mappings` `10.2.4` built for `aarch64` so `vendor` inside `super` mounts) ran cleanly before `systemd-udevd`, mounting `apnhlos`, `dsp`, `modem`, `persist`, `persist-fastrpc`, and `vendor` read-only and exposing `/run/msm-firmware-loader/target`.
- Both `cdsp` (`remoteproc1`) and `adsp` (`remoteproc2`) booted cleanly at early boot.
- `remoteproc0` (`modem`) stayed `offline` until Qualcomm userspace daemons (`libqrtr`, `rmtfs -r -P -s`, `pd-mapper`, `tqftpserv`) were installed and started; `rmtfs` automatically booted `modem.mbn` using `modemst1` (`sda1`), `modemst2` (`sda2`), `fsc` (`sda3`), and `fsg` (`sdf1`).

### 3. Display, Touch, and 3D GPU `[V]`

- Panel `samsung,s6e3fc3-ams646yd04` came up cleanly as `DSI-1` at **`1080×2400 @ 90.00 Hz`** (60 Hz mode also enumerated).
- Touchscreen `stmfts` (`i2c-7/7-0049`, `CONFIG_TOUCHSCREEN_STMFTS_FTS5CU56A=y`) worked out of the box in Wayland/Hyprland.
- Adreno 618 loaded `qcom/a630_sqe.fw` and `qcom/a630_gmu.bin` via `msm_dpu` DRM (`msm 1.12.0`). Hyprland `0.57.2` + `mesa` + `vulkan-freedreno` (`Qualcomm Turnip Adreno (TM) 618`) rendered smoothly at 90 Hz.
- Note from postmarketOS wiki (not yet re-tested): changing OLED brightness may trigger artifacts; avoid enabling automatic brightness until tested.

### 4. Wi-Fi (`ath10k_snoc` / WCN3990) `[V]`

- Once `rmtfs`, `pd-mapper`, and `tqftpserv` booted `modem`, `ath10k_snoc` initialized QMI (`chip_id 0x150`, `board_id 0xff`, `WLAN.HL.3.2.2-00715-QCAHLSWMTPLZ-1`).
- **Critical `board-2.bin` finding:** Upstream `linux-firmware-atheros` does not contain the `a52q` board entry, and `sm7125-mainline/firmware-qcom-sm7125-ath10k`'s `board-2.json` only lists `bus=snoc,qmi-board-id=ff,qmi-chip-id=150,variant=samsung_a52q` — whereas `ath10k_snoc` on `6.14.7-sm7125+` actually requests **`bus=snoc,qmi-board-id=ff,qmi-chip-id=150`** (without `,variant=samsung_a52q`).
- Encoding `bdwlan-a52q-a72q.bin` with both names in `/usr/lib/firmware/ath10k/WCN3990/hw1.0/board-2.bin` (and copying raw `bdwlan-a52q-a72q.bin` as `board.bin`) brought up **`wld0`** cleanly on reboot, scanning both 2.4 GHz and 5 GHz WPA2 networks at 100% signal.
- Note: retrying `modprobe -r ath10k_snoc && modprobe ath10k_snoc` without rebooting after an initial failed board fetch fails with `host capability request rejected: 90`; always test after a clean reboot.

### 5. Bluetooth (`hci0` / WCN399x) `[V]`

- `hci_qca` downloaded `qca/apbtfw11.tlv` and `qca/apnv11.bin` and completed UART setup, but `hci0` remained unconfigured (`No default controller available` in `bluetoothctl`) because no BD_ADDR was programmed.
- Setting a locally-administered static public address with `btmgmt --index 0 public-addr <MAC>` immediately brought `hci0` (`Manufacturer: 0x001d`) online and powered on. Persisted via a boot-time oneshot unit after `bluetooth.service`.

### 6. Audio, Battery, and USB `[V]`

- **Audio:** SoundWire controllers + `wcd938x` codec bound and registered `/dev/snd/pcmC0D{0,1,2}{p,c}` and `Galaxy A52 Headset Jack` (`input5`). Galaxy A52 ALSA UCM2 profiles installed from `sm7125-mainline/alsa-ucm-conf`; end-to-end speaker playback verification pending.
- **Power:** `sm5714_fg` fuel gauge and `sm5714_charger` reported accurate battery percentage and charging state.
- **USB:** ConfigFS ECM Ethernet gadget (`usb0`, `172.16.42.1/24`) came up reliably on every boot for SSH access.
- **Pacman note:** `sm7125-mainline` config leaves `CONFIG_SECURITY_LANDLOCK` unset, so `pacman 7` requires `DisableSandbox` in `/etc/pacman.conf` unless `CONFIG_SECURITY_LANDLOCK=y` is enabled in the kernel config.
