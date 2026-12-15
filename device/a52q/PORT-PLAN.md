<!-- SPDX-License-Identifier: MIT -->
# Port Plan — Samsung Galaxy A52 4G (`a52q`, `SM-A525F`)

## Goal

Bring Samsung Galaxy A52 4G (`SM-A525F`, Qualcomm Snapdragon 720G / `SM7125`) from working standalone Arch Linux ARM + Hyprland bring-up into a full, clean `omamobile` device package (`omamobile-device-a52q`) running `omamobile-shell` on a mainline kernel.

## Current Milestone Status

- [x] **M0 — Bootloader & Storage:** U-Boot (`sm7125-samsung-a52q`) + `emptyDTBO.img` + disabled `vbmeta` + UEFI `systemd-boot` booting 4K-sector GPT rootfs inside UFS `userdata` (expanded to full 105 GiB).
- [x] **M1 — Display, Touch, GPU, USB SSH:** 90 Hz `s6e3fc3` OLED, `stmfts` touch, Adreno 618 Turnip/Freedreno, Hyprland 0.57.2, Firefox/Chromium, USB ConfigFS ECM (`172.16.42.1`).
- [x] **M2 — Wireless & Firmware:** `msm-firmware-loader` + `make-dynpart-mappings`, `qrtr` + `rmtfs` + `pd-mapper` + `tqftpserv`, `ath10k_snoc` Wi-Fi (`wld0`, 2.4 & 5 GHz), Bluetooth `hci0` with persistent public BD_ADDR.
- [ ] **M3 — Kernel Alignment (`linux-omamobile`):** Enable `CONFIG_SECURITY_LANDLOCK=y` (so `pacman` sandboxing works natively) and evaluate rebasing `sm7125-samsung-a52q` patches onto `derekross/linux-omamobile` (`v7.3+`).
- [ ] **M4 — `omamobile-shell` & Device Package (`omamobile-device-a52q`):** Package the `a52q` initramfs subpartition hook, `ath10k` `board-2.bin` builder/hook, `a52-bt-addr.service`, and Galaxy A52 ALSA UCM2 configs alongside `omamobile-shell`.
- [ ] **M5 — Audio & Brightness Verification:** Test stereo speaker & headset jack audio via PipeWire + `omamobile-audio`; investigate OLED brightness artifact report.
- [ ] **M6 — Suspend & Power Baseline:** Measure `s2idle` standby drain, wake sources (Power button / touch), and Wi-Fi reconnect after resume.
- [ ] **M7 — Modem & Sensors:** Test ModemManager over QRTR/QMI for SMS and mobile data; evaluate `hexagonrpcd` + `libssc` sensor bring-up.

## Safety Rules for `a52q`

- Single-slot Samsung device: never write `xbl`, `abl`, `tz`, `efs`, `sec_efs`, `persist`, `modemst1`, `modemst2`, `fsc`, `fsg`, `param`, or `steady`.
- Always keep `BOOT_METHOD=ram-only` in `device/a52q/device.conf` until `omamobile` tooling gains explicit single-slot U-Boot/UMS or Heimdall support.
- Back up NV partitions (`efs`, `sec_efs`, `persist`, `modemst1`, `modemst2`, `fsc`, `fsg`) locally offline before experimenting with modem write paths; never commit backups, IMEIs, or serial numbers.
